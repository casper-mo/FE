# Preview Deployments

## What Are Preview Deployments?

Preview deployments are **temporary, isolated environments** created automatically for every pull request or branch. They let reviewers see and test changes in a real deployment before merging to main.

```
PR #42: feat/new-checkout
        │
        ▼
  Auto-deploy to:
  https://my-app-pr-42.vercel.app
        │
        ▼
  Reviewers test the live preview
        │
        ▼
  PR merged → preview destroyed
```

---

## Why Preview Deployments?

| Benefit                  | Description                                    |
| ------------------------ | ---------------------------------------------- |
| **Visual review**        | See actual UI, not just code diff              |
| **Catch regressions**    | Test real behavior before merge                |
| **Stakeholder feedback** | Non-technical reviewers can test the preview   |
| **E2E testing**          | Run Playwright/Cypress against the preview URL |
| **Parallel development** | Multiple PRs each get their own environment    |

> [!tip] Speed Up Reviews
> Preview links in PR comments dramatically speed up code reviews. Reviewers can click the link instead of checking out the branch locally.

---

## Vercel: Automatic Per-PR Previews

Vercel provides preview deployments **out of the box** for every push.

### How It Works

1. Push to any branch → Vercel builds and deploys automatically
2. Preview URL generated: `https://<project>-<hash>-<team>.vercel.app`
3. Comment added to PR with preview link
4. Branch deleted/PR merged → preview remains accessible for a period

### Configuration

```json
// vercel.json
{
  "git": {
    "deploymentEnabled": {
      "main": true,
      "preview": true
    }
  },
  "headers": [
    {
      "source": "/(.*)",
      "has": [{ "type": "host", "value": "(?!my-app\\.com)" }],
      "headers": [{ "key": "X-Robots-Tag", "value": "noindex" }]
    }
  ]
}
```

### Environment Variables per Branch

```bash
# Vercel dashboard → Settings → Environment Variables
# Scope: Preview, Production, Development

# Preview-specific variables
NEXT_PUBLIC_API_URL=https://staging-api.example.com   # Preview
NEXT_PUBLIC_API_URL=https://api.example.com           # Production
```

> [!warning] Preview Security
> Preview deployments are publicly accessible by default. Use **Vercel Authentication** or **Password Protection** for sensitive previews.

---

## Custom Preview with GitHub Actions

For non-Vercel setups, build your own preview pipeline.

### Using AWS S3 + CloudFront

```yaml
# .github/workflows/preview.yml
name: Preview Deployment

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  deploy-preview:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "pnpm"

      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          NEXT_PUBLIC_API_URL: https://staging-api.example.com

      # Deploy to S3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Deploy to S3
        run: |
          aws s3 sync out/ s3://previews-bucket/pr-${{ github.event.number }}/ --delete

      # Comment on PR with preview URL
      - name: Comment Preview URL
        uses: actions/github-script@v7
        with:
          script: |
            const url = `https://previews.example.com/pr-${context.issue.number}`;
            const body = `## 🔗 Preview Deployment\n\nPreview: ${url}\n\nBuilt from commit: ${context.sha.substring(0, 7)}`;

            // Find existing comment
            const comments = await github.rest.issues.listComments({
              ...context.repo,
              issue_number: context.issue.number,
            });

            const existing = comments.data.find(c =>
              c.body.includes('Preview Deployment') && c.user.type === 'Bot'
            );

            if (existing) {
              await github.rest.issues.updateComment({
                ...context.repo,
                comment_id: existing.id,
                body,
              });
            } else {
              await github.rest.issues.createComment({
                ...context.repo,
                issue_number: context.issue.number,
                body,
              });
            }
```

### Cleanup on PR Close

```yaml
# .github/workflows/preview-cleanup.yml
name: Cleanup Preview

on:
  pull_request:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Delete preview
        run: |
          aws s3 rm s3://previews-bucket/pr-${{ github.event.number }}/ --recursive
```

---

## Docker-Based Previews

```yaml
# .github/workflows/preview-docker.yml
name: Docker Preview

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build Docker Image
        run: |
          docker build -t preview:pr-${{ github.event.number }} .

      - name: Deploy to Preview Environment
        run: |
          # Deploy to your container orchestrator
          # E.g., Railway, Fly.io, Render, etc.
          flyctl deploy \
            --app my-app-pr-${{ github.event.number }} \
            --image preview:pr-${{ github.event.number }}
```

---

## Environment Variables per Environment

```bash
# Structure
.env.local          # Local development (gitignored)
.env.development    # Development defaults
.env.staging        # Staging/Preview environment
.env.production     # Production values
```

```ts
// lib/env.ts — Runtime environment configuration
const envConfig = {
  development: {
    apiUrl: "http://localhost:3001",
    analyticsId: "",
    debug: true,
  },
  preview: {
    apiUrl: "https://staging-api.example.com",
    analyticsId: "UA-STAGING",
    debug: true,
  },
  production: {
    apiUrl: "https://api.example.com",
    analyticsId: "UA-PROD-123",
    debug: false,
  },
};

type Environment = keyof typeof envConfig;

const env = (process.env.NEXT_PUBLIC_APP_ENV || "development") as Environment;

export const config = envConfig[env];
```

---

## Database Branches for Previews

Modern databases support branching — each preview gets its own database.

### PlanetScale

```yaml
# Create a database branch per PR
- name: Create Database Branch
  run: |
    pscale branch create my-db pr-${{ github.event.number }} --from main

    # Get connection string
    CONN=$(pscale connect my-db pr-${{ github.event.number }} --execute 'SELECT 1')
  env:
    PLANETSCALE_TOKEN: ${{ secrets.PLANETSCALE_TOKEN }}
```

### Neon (Postgres)

```yaml
- name: Create Neon Branch
  run: |
    BRANCH=$(neon branches create \
      --project-id ${{ secrets.NEON_PROJECT_ID }} \
      --name pr-${{ github.event.number }} \
      --parent main)

    echo "DATABASE_URL=$BRANCH" >> $GITHUB_ENV
  env:
    NEON_API_KEY: ${{ secrets.NEON_API_KEY }}
```

> [!tip] Database Branching
> Database branches let preview environments have **isolated data** without affecting production. Changes are tested against a copy of the real schema and seed data.

---

## Protection and Access Control

### Require Preview Approval

```yaml
# Only deploy previews from trusted contributors
jobs:
  deploy-preview:
    if: |
      github.event.pull_request.author_association == 'MEMBER' ||
      github.event.pull_request.author_association == 'OWNER' ||
      github.event.pull_request.author_association == 'COLLABORATOR'
    runs-on: ubuntu-latest
    steps: # ...
```

### Password Protection

```ts
// middleware.ts — Protect preview deployments
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Only protect preview environments
  if (process.env.VERCEL_ENV !== "preview") {
    return NextResponse.next();
  }

  const authHeader = request.headers.get("authorization");
  if (!authHeader) {
    return new NextResponse("Authentication required", {
      status: 401,
      headers: { "WWW-Authenticate": "Basic" },
    });
  }

  const [user, pass] = atob(authHeader.split(" ")[1]).split(":");
  if (user === "preview" && pass === process.env.PREVIEW_PASSWORD) {
    return NextResponse.next();
  }

  return new NextResponse("Unauthorized", { status: 401 });
}
```

### E2E Tests Against Preview

```yaml
e2e-tests:
  needs: deploy-preview
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - run: npx playwright install --with-deps
    - run: npx playwright test
      env:
        BASE_URL: ${{ needs.deploy-preview.outputs.preview-url }}
```

---

## Comparison of Preview Platforms

| Platform   | Auto PR Previews | Custom Domains | Free Tier | Database Branching |
| ---------- | ---------------- | -------------- | --------- | ------------------ |
| Vercel     | ✅               | ✅             | ✅        | Via integrations   |
| Netlify    | ✅               | ✅             | ✅        | No                 |
| Railway    | ✅               | ✅             | Limited   | Yes                |
| Fly.io     | Manual           | ✅             | ✅        | No                 |
| Render     | ✅               | ✅             | ✅        | No                 |
| Cloudflare | ✅               | ✅             | ✅        | Via D1             |

---

## Key Takeaways

- Preview deployments create **isolated, per-PR environments** automatically
- Vercel/Netlify provide this out of the box — zero config
- For custom setups, use GitHub Actions + S3 or Docker deployment
- Use **database branching** (PlanetScale, Neon) for data isolation
- Configure **different env vars** per environment (dev, preview, prod)
- Protect previews with authentication for sensitive apps
- Run **E2E tests against preview URLs** for full confidence before merge
- Clean up preview environments when PRs are closed
