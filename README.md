# Deralis Digital

Production website for **Deralis Digital**, a French web development agency specialising in Next.js web applications, internal tools, and automation for SMEs.

Website: [deralisdigital.com](https://www.deralisdigital.com)

---

## Tech Stack

| Layer      | Technology                          |
| ---------- | ----------------------------------- |
| Framework  | **Next.js 15** (App Router)         |
| Language   | **TypeScript** (strict mode)        |
| Styling    | **Tailwind CSS v4**                 |
| Animations | **Framer Motion**                   |
| i18n       | **next-intl** (FR / EN)             |
| Email      | **Resend** (API route)              |
| Hosting    | **Vercel**                          |

## What This Codebase Demonstrates

This repository is a portfolio-ready snapshot of a production Next.js 15 application. It demonstrates:

### Architecture

- **App Router with dynamic locale segments** — `[locale]` routing powered by `next-intl` middleware, enabling fully localised pages without route duplication
- **Server and Client Components** — metadata generation, `setRequestLocale`, and `getMessages` handled server-side; interactive UI isolated in `"use client"` components
- **API Routes** — server-side contact form endpoint with input validation and transactional email delivery via Resend

### TypeScript

- Strict typing across the entire codebase: page props with `Promise<{ locale: string }>`, translation key inference via `useTranslations`, typed form state, and discriminated union patterns for UI status
- No `any` — all component props, API payloads, and configuration objects are explicitly typed

### Component Structure

- Feature-based organisation: `components/home/`, `components/layout/`, `components/contact/`, `components/seo/`, `components/about/`
- Reusable patterns: data-driven rendering from const arrays, icon maps, and translation key iteration
- Clean separation between layout shells, page-level composition, and atomic UI components

### Performance and SEO

- Structured data via JSON-LD components (`Organization`, `WebSite`, `LocalBusiness`, `Service`, `Breadcrumb`)
- Dynamic `generateMetadata` with per-locale OpenGraph and Twitter cards
- Programmatic `sitemap.ts` and `robots.ts` generation
- Static rendering with `generateStaticParams` and `setRequestLocale`

### Internationalisation

- Full bilingual support (French and English) using `next-intl`
- Locale-aware middleware with `as-needed` prefix strategy (default locale has no URL prefix)
- Centralised message files (`messages/en.json`, `messages/fr.json`) with nested key structure

### Styling

- Tailwind CSS v4 with a custom design token system via CSS custom properties (`--dd-bg`, `--dd-accent`, `--dd-text-*`, `--dd-grad-*`)
- Gradient border and glow utilities built with CSS masks
- Dark-first responsive design with consistent spacing and typography scale

## Project Structure

```
app/
  [locale]/              Locale-scoped pages (home, services, projects, about, contact, legal)
  api/contact/           Server-side contact form handler
  globals.css            Tailwind theme and custom utilities
  layout.tsx             Root layout with font loading
  sitemap.ts             Dynamic sitemap generation
  robots.ts              Robots.txt generation

components/
  home/                  Homepage sections (Hero, Services, Approach, FAQ, etc.)
  layout/                Header with mobile nav, Footer
  contact/               Multi-field contact form with status handling
  seo/                   JSON-LD structured data components
  about/                 Screenshot gallery with lightbox modal

i18n/                    Routing, navigation, and request config for next-intl
messages/                Translation JSON files (en, fr)
public/                  Static assets (icons, images, manifest)
```

## Local Development

```bash
npm install
cp .env.example .env    # Configure Resend API credentials
npm run dev
```

## Portfolio Note

This is a **portfolio version** of the repository. Client names, production URLs, pricing, and credentials have been redacted. The full file structure, architecture, and technical implementation are preserved to demonstrate engineering quality and approach.

---

Built by [Deralis Digital](https://www.deralisdigital.com)
