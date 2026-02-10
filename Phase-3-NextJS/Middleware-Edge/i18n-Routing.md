# Internationalization (i18n) Routing

## Overview

Internationalization in Next.js involves detecting the user's locale, routing them to the correct language version, and rendering translated content. With the App Router, i18n is typically handled via **middleware** (locale detection + routing) and **libraries** like `next-intl` for translations.

---

## URL-Based Routing Strategies

### 1. Sub-path Routing (Recommended)

```
/en/about
/ar/about
/fr/about
```

### 2. Domain-Based Routing

```
en.mysite.com/about
ar.mysite.com/about
fr.mysite.com/about
```

### 3. Cookie/Header-Based (No URL change)

```
mysite.com/about  → reads Accept-Language or cookie
```

> [!tip] **Sub-path routing** is the recommended approach. It's SEO-friendly (each locale has a unique URL), easy to implement, and compatible with static generation.

---

## Middleware: Locale Detection & Redirect

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

const locales = ["en", "ar", "fr", "de", "es"] as const;
const defaultLocale = "en";

type Locale = (typeof locales)[number];

function getLocaleFromHeaders(request: NextRequest): Locale {
  const acceptLanguage = request.headers.get("accept-language") ?? "";

  // Parse Accept-Language header: "en-US,en;q=0.9,ar;q=0.8"
  const preferred = acceptLanguage
    .split(",")
    .map((lang) => {
      const [code, q] = lang.trim().split(";q=");
      return {
        code: code.split("-")[0].toLowerCase(), // "en-US" → "en"
        quality: q ? parseFloat(q) : 1,
      };
    })
    .sort((a, b) => b.quality - a.quality);

  for (const { code } of preferred) {
    if (locales.includes(code as Locale)) {
      return code as Locale;
    }
  }

  return defaultLocale;
}

function getLocaleFromCookie(request: NextRequest): Locale | null {
  const cookie = request.cookies.get("NEXT_LOCALE")?.value;
  if (cookie && locales.includes(cookie as Locale)) {
    return cookie as Locale;
  }
  return null;
}

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Skip internal paths
  if (
    pathname.startsWith("/_next") ||
    pathname.startsWith("/api") ||
    pathname.includes(".") // Static files
  ) {
    return NextResponse.next();
  }

  // Check if the pathname already has a locale
  const pathnameLocale = locales.find(
    (locale) => pathname.startsWith(`/${locale}/`) || pathname === `/${locale}`
  );

  if (pathnameLocale) {
    // Locale already in URL — pass through
    const response = NextResponse.next();
    response.headers.set("x-locale", pathnameLocale);
    return response;
  }

  // Detect locale: cookie > Accept-Language header > default
  const locale = getLocaleFromCookie(request) ?? getLocaleFromHeaders(request);

  // Redirect to localized path
  const url = request.nextUrl.clone();
  url.pathname = `/${locale}${pathname}`;

  const response = NextResponse.redirect(url);
  response.cookies.set("NEXT_LOCALE", locale, {
    maxAge: 60 * 60 * 24 * 365, // 1 year
    path: "/",
  });

  return response;
}

export const config = {
  matcher: [
    "/((?!_next|api|favicon.ico|images|fonts|.*\\..*).*)",
  ],
};
```

> [!info] This middleware redirects `/about` to `/en/about` (or the user's preferred locale). Once the cookie is set, subsequent visits respect the user's choice.

---

## App Structure with Locale Segments

```
app/
  [locale]/
    layout.tsx        ← Locale-aware layout
    page.tsx          ← Home page
    about/
      page.tsx
    contact/
      page.tsx
  api/
    ...
```

### Dynamic Locale Layout

```tsx
// app/[locale]/layout.tsx
import { notFound } from "next/navigation";

const locales = ["en", "ar", "fr", "de", "es"];

export default async function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;

  if (!locales.includes(locale)) {
    notFound();
  }

  const direction = locale === "ar" ? "rtl" : "ltr";

  return (
    <html lang={locale} dir={direction}>
      <body>{children}</body>
    </html>
  );
}

export function generateStaticParams() {
  return locales.map((locale) => ({ locale }));
}
```

---

## Using `next-intl`

[`next-intl`](https://next-intl-docs.vercel.app/) is the most popular i18n library for Next.js App Router.

### Installation

```bash
npm install next-intl
```

### Message Files

```json
// messages/en.json
{
  "HomePage": {
    "title": "Welcome to our platform",
    "description": "Build amazing things with Next.js",
    "cta": "Get Started"
  },
  "Navigation": {
    "home": "Home",
    "about": "About",
    "contact": "Contact"
  },
  "Common": {
    "loading": "Loading...",
    "error": "Something went wrong"
  }
}
```

```json
// messages/ar.json
{
  "HomePage": {
    "title": "مرحباً بكم في منصتنا",
    "description": "ابنِ أشياء مذهلة مع Next.js",
    "cta": "ابدأ الآن"
  },
  "Navigation": {
    "home": "الرئيسية",
    "about": "عن الموقع",
    "contact": "اتصل بنا"
  },
  "Common": {
    "loading": "جاري التحميل...",
    "error": "حدث خطأ ما"
  }
}
```

### Configuration

```ts
// i18n/request.ts
import { getRequestConfig } from "next-intl/server";
import { routing } from "./routing";

export default getRequestConfig(async ({ requestLocale }) => {
  let locale = await requestLocale;

  if (!locale || !routing.locales.includes(locale as any)) {
    locale = routing.defaultLocale;
  }

  return {
    locale,
    messages: (await import(`@/messages/${locale}.json`)).default,
  };
});
```

```ts
// i18n/routing.ts
import { defineRouting } from "next-intl/routing";
import { createNavigation } from "next-intl/navigation";

export const routing = defineRouting({
  locales: ["en", "ar", "fr", "de", "es"],
  defaultLocale: "en",
});

export const { Link, redirect, usePathname, useRouter } =
  createNavigation(routing);
```

### Middleware with `next-intl`

```ts
// middleware.ts
import createMiddleware from "next-intl/middleware";
import { routing } from "./i18n/routing";

export default createMiddleware(routing);

export const config = {
  matcher: ["/((?!api|_next|.*\\..*).*)"],
};
```

> [!tip] `next-intl` provides its own middleware that handles locale detection, redirection, and cookie management. You don't need to write your own.

### Server Component Usage

```tsx
// app/[locale]/page.tsx
import { useTranslations } from "next-intl";
import { Link } from "@/i18n/routing";

export default function HomePage() {
  const t = useTranslations("HomePage");

  return (
    <div>
      <h1>{t("title")}</h1>
      <p>{t("description")}</p>
      <Link href="/about">{t("cta")}</Link>
    </div>
  );
}
```

### Client Component Usage

```tsx
"use client";

import { useTranslations } from "next-intl";

export function ContactForm() {
  const t = useTranslations("ContactForm");

  return (
    <form>
      <label>{t("name")}</label>
      <input name="name" placeholder={t("namePlaceholder")} />

      <label>{t("email")}</label>
      <input name="email" type="email" placeholder={t("emailPlaceholder")} />

      <button type="submit">{t("submit")}</button>
    </form>
  );
}
```

---

## RTL (Right-to-Left) Support

### Setting Direction in Layout

```tsx
// app/[locale]/layout.tsx
const RTL_LOCALES = ["ar", "he", "fa", "ur"];

export default async function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;
  const dir = RTL_LOCALES.includes(locale) ? "rtl" : "ltr";

  return (
    <html lang={locale} dir={dir}>
      <body className={dir === "rtl" ? "font-arabic" : "font-sans"}>
        {children}
      </body>
    </html>
  );
}
```

### Tailwind CSS RTL Utilities

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  content: ["./app/**/*.{ts,tsx}", "./components/**/*.{ts,tsx}"],
  theme: {
    extend: {
      fontFamily: {
        arabic: ["Cairo", "Noto Sans Arabic", "sans-serif"],
      },
    },
  },
  plugins: [],
};

export default config;
```

Using logical properties with Tailwind:

```tsx
// These automatically flip for RTL
<div className="ms-4">   {/* margin-inline-start: 1rem */}
<div className="me-4">   {/* margin-inline-end: 1rem */}
<div className="ps-4">   {/* padding-inline-start: 1rem */}
<div className="pe-4">   {/* padding-inline-end: 1rem */}
<div className="text-start"> {/* text-align: start (left in LTR, right in RTL) */}
<div className="float-start"> {/* float: inline-start */}
```

> [!tip] Use CSS **logical properties** (`margin-inline-start`, `padding-inline-end`) instead of physical ones (`margin-left`, `padding-right`). Tailwind's `ms-`, `me-`, `ps-`, `pe-` utilities map to logical properties and automatically adapt to RTL.

### RTL-Aware Component Example

```tsx
"use client";

import { useLocale } from "next-intl";

export function Sidebar() {
  const locale = useLocale();
  const isRTL = ["ar", "he", "fa"].includes(locale);

  return (
    <aside
      className={`
        fixed top-0 h-full w-64 bg-gray-900 text-white
        ${isRTL ? "right-0" : "left-0"}
      `}
    >
      <nav className="p-4">
        {/* Navigation items */}
      </nav>
    </aside>
  );
}
```

---

## Language Switcher Component

```tsx
"use client";

import { useLocale } from "next-intl";
import { usePathname, useRouter } from "@/i18n/routing";

const languages = [
  { code: "en", label: "English", flag: "🇺🇸" },
  { code: "ar", label: "العربية", flag: "🇸🇦" },
  { code: "fr", label: "Français", flag: "🇫🇷" },
  { code: "de", label: "Deutsch", flag: "🇩🇪" },
  { code: "es", label: "Español", flag: "🇪🇸" },
] as const;

export function LanguageSwitcher() {
  const locale = useLocale();
  const router = useRouter();
  const pathname = usePathname();

  function handleChange(newLocale: string) {
    router.replace(pathname, { locale: newLocale });
  }

  return (
    <div className="flex gap-2">
      {languages.map((lang) => (
        <button
          key={lang.code}
          onClick={() => handleChange(lang.code)}
          className={`
            px-3 py-1 rounded
            ${locale === lang.code
              ? "bg-blue-600 text-white"
              : "bg-gray-200 text-gray-800 hover:bg-gray-300"
            }
          `}
        >
          {lang.flag} {lang.label}
        </button>
      ))}
    </div>
  );
}
```

---

## SEO: Alternate `hreflang` Tags

```tsx
// app/[locale]/layout.tsx
import { locales } from "@/i18n/routing";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;

  return {
    alternates: {
      canonical: `https://mysite.com/${locale}`,
      languages: Object.fromEntries(
        locales.map((l) => [l, `https://mysite.com/${l}`])
      ),
    },
  };
}
```

Generated HTML:

```html
<link rel="alternate" hreflang="en" href="https://mysite.com/en" />
<link rel="alternate" hreflang="ar" href="https://mysite.com/ar" />
<link rel="alternate" hreflang="fr" href="https://mysite.com/fr" />
```

---

## Key Takeaways

> [!summary]
> - Use **sub-path routing** (`/en/about`, `/ar/about`) for SEO-friendly i18n
> - Middleware detects the locale via cookies, `Accept-Language` header, or URL and redirects accordingly
> - `next-intl` is the go-to library — provides middleware, hooks, navigation helpers, and Server Component support
> - Use a `[locale]` dynamic segment in your App Router structure
> - For **RTL** languages, set `dir="rtl"` on `<html>` and use CSS logical properties (`ms-`, `me-`, `ps-`, `pe-`)
> - Tailwind's logical property utilities (`ms-`, `me-`, `text-start`) automatically adapt to text direction
> - Always include `hreflang` tags in metadata for proper SEO across locales
> - Use `generateStaticParams` to pre-render pages for all locales at build time
