# Self-Hosting Next.js

Not every project runs on Vercel. You can self-host Next.js on any Node.js server, Docker container, or cloud VM. This guide covers the essential patterns: standalone output, Docker, PM2, and Nginx reverse proxy.

---

## Standalone Output

The `output: 'standalone'` option creates a self-contained build that includes only the necessary `node_modules` — no need to install all dependencies in production.

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

After `next build`, the `.next/standalone` directory contains everything needed to run your app:

```
.next/standalone/
  ├── server.js          ← Entry point
  ├── node_modules/      ← Only production dependencies
  ├── package.json
  └── .next/
       └── ...

# You still need to copy static and public files:
.next/static/  →  .next/standalone/.next/static/
public/        →  .next/standalone/public/
```

```bash
# Build and run standalone
next build
cp -r .next/static .next/standalone/.next/static
cp -r public .next/standalone/public
cd .next/standalone
node server.js
```

> [!tip]
> The standalone output reduces Docker image sizes dramatically — from 500MB+ (full `node_modules`) to ~80-150MB (only what's needed).

---

## Docker Multi-Stage Build

The recommended Dockerfile for Next.js uses multi-stage builds to minimize the final image size:

```dockerfile
# Stage 1: Install dependencies
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci --only=production

# Stage 2: Build the application
FROM node:20-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# Stage 3: Production runner
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Create non-root user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy built assets
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

### `.dockerignore`

```
node_modules
.next
.git
*.md
.env*.local
```

### Build and Run

```bash
# Build the image
docker build -t my-nextjs-app .

# Run the container
docker run -p 3000:3000 \
  -e DATABASE_URL="postgresql://..." \
  -e NEXTAUTH_SECRET="..." \
  my-nextjs-app

# Or with Docker Compose
```

> [!note]
> The multi-stage build keeps the final image small by discarding the build tools and full `node_modules`. Only the standalone output, static files, and the Node.js runtime are included.

---

## Docker Compose

```yaml
# docker-compose.yml
version: "3.8"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - NEXTAUTH_SECRET=my-secret
      - NEXTAUTH_URL=https://myapp.com
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

```bash
docker compose up -d
```

---

## PM2 Process Manager

PM2 keeps your Next.js app running, restarts on crash, and manages clustering:

```bash
# Install PM2 globally
npm install -g pm2

# Build your app
npm run build

# Start with PM2
pm2 start npm --name "my-nextjs-app" -- start

# Or with standalone output
pm2 start .next/standalone/server.js --name "my-nextjs-app"
```

### PM2 Ecosystem File

```js
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "my-nextjs-app",
      script: ".next/standalone/server.js",
      instances: "max",        // Use all CPU cores
      exec_mode: "cluster",    // Cluster mode for load balancing
      env: {
        NODE_ENV: "production",
        PORT: 3000,
      },
      env_production: {
        NODE_ENV: "production",
        PORT: 3000,
      },
      max_memory_restart: "500M",
      log_date_format: "YYYY-MM-DD HH:mm:ss",
      error_file: "./logs/error.log",
      out_file: "./logs/output.log",
    },
  ],
};
```

```bash
pm2 start ecosystem.config.js --env production
pm2 save      # Save process list for reboot persistence
pm2 startup   # Generate startup script
```

> [!warning]
> When using PM2 cluster mode, be aware that ISR and in-memory caches are **per-process**. Consider using a shared cache (Redis) for consistent caching across instances.

---

## Nginx Reverse Proxy

Nginx handles SSL termination, static file serving, and proxies to your Next.js app:

```nginx
# /etc/nginx/sites-available/my-nextjs-app
server {
    listen 80;
    server_name myapp.com www.myapp.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name myapp.com www.myapp.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/myapp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myapp.com/privkey.pem;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Proxy to Next.js
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Cache static assets
    location /_next/static {
        proxy_pass http://127.0.0.1:3000;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Serve public files directly (optional optimization)
    location /favicon.ico {
        proxy_pass http://127.0.0.1:3000;
        add_header Cache-Control "public, max-age=86400";
    }
}
```

```bash
# Enable the site
sudo ln -s /etc/nginx/sites-available/my-nextjs-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> [!tip]
> Use **Certbot** for free SSL certificates from Let's Encrypt:
> ```bash
> sudo certbot --nginx -d myapp.com -d www.myapp.com
> ```

---

## Systemd Service (Alternative to PM2)

```ini
# /etc/systemd/system/nextjs.service
[Unit]
Description=Next.js Application
After=network.target

[Service]
Type=simple
User=deploy
WorkingDirectory=/opt/my-nextjs-app/.next/standalone
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=10
Environment=NODE_ENV=production
Environment=PORT=3000

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable nextjs
sudo systemctl start nextjs
sudo systemctl status nextjs
```

---

## Health Check Endpoint

Add a health check for load balancers and monitoring:

```tsx
// app/api/health/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    status: "ok",
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  });
}
```

---

## Deployment Checklist

- [ ] Set `output: 'standalone'` in `next.config.ts`
- [ ] Create a multi-stage Dockerfile
- [ ] Configure environment variables (never hardcode secrets)
- [ ] Set up Nginx for SSL termination and static file caching
- [ ] Use PM2 or systemd for process management and auto-restart
- [ ] Add a health check endpoint
- [ ] Set up log rotation and monitoring
- [ ] Configure firewall to only expose ports 80/443

> [!note]
> Self-hosting means **you're responsible** for: SSL certificates, scaling, caching layer, CDN, monitoring, log management, security updates, and zero-downtime deployments. Evaluate whether the operational cost is worth it versus a managed platform.

---

## Key Takeaways

- Use `output: 'standalone'` to create a self-contained production build
- Multi-stage Docker builds keep images small (~100MB vs 500MB+)
- PM2 provides clustering, auto-restart, and process management
- Nginx handles SSL, HTTP/2, security headers, and static asset caching
- Always run as a non-root user in Docker for security
- Set `HOSTNAME=0.0.0.0` in Docker so the server binds to all interfaces
- Add health checks for load balancer integration and monitoring
