# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Essential Commands

```bash
# Development
pnpm dev                 # Start development server
pnpm build               # Build for production
pnpm start               # Start production server

# Code Quality
pnpm lint                # Run ESLint with cache
pnpm lint:fix            # Fix ESLint issues automatically
pnpm prettier            # Format code with Prettier

# Package Management
pnpm i                   # Install dependencies (PNPM required, not npm/yarn)
```

**Note:** This project requires Node.js >=20.0.0 and PNPM >=8.0.0. NPM and Yarn are explicitly disabled.

## Architecture Overview

**Tech Stack:**
- Next.js 14 with App Router and React Server Components
- Supabase for serverless database operations
- TypeScript with strict ESLint configuration (Airbnb + TypeScript)
- Tailwind CSS for styling with shadcn/ui components
- next-intl for internationalization (9 languages supported)

**Key Architectural Patterns:**
- Server-side rendering with React Server Components
- Internationalized routing (`/[locale]/...`)
- Database operations via Supabase client-side and SSR adapters
- Form handling with react-hook-form + Zod validation
- Component library using Radix UI primitives with Tailwind variants

## Project Structure

```
app/[locale]/              # Internationalized app routes
├── (with-footer)/         # Route group with shared footer layout
│   ├── (home)/           # Home page with search and AI tool listings
│   ├── ai/[websiteName]/ # Individual AI tool detail pages
│   ├── category/[code]/  # Category-based filtering
│   ├── explore/          # Browse all tools with pagination
│   └── startup/          # Startup listings page
├── api/                  # API routes for form submissions and cron jobs
└── [...rest]/            # Catch-all for 404 handling

components/
├── ui/                   # shadcn/ui components (form, input, select, etc.)
├── home/                 # Navigation, search, and layout components  
├── webNav/               # AI tool card components
└── seo/                  # SEO and analytics scripts

db/supabase/              # Database schema and types
├── client.ts             # Supabase client configuration
├── types.d.ts            # Generated TypeScript types
└── *.sql                 # Schema and seed data scripts

lib/                      # Utilities and constants
messages/                 # i18n translation files (9 languages)
```

## Database Architecture

**Core Tables:**
- `web_navigation`: Main AI tools data (name, URL, description, categories, pricing)
- `category`: Tool categories with i18n support
- `submit`: User-submitted tools pending review

**Key Features:**
- Automatic submission system via Tap4 AI crawler integration
- Category-based filtering and search functionality
- Markdown content support for tool descriptions
- Multi-language content structure

## Environment Configuration

**Required Variables:**
```env
NEXT_PUBLIC_SITE_URL          # Site domain
NEXT_PUBLIC_SUPABASE_URL      # Supabase project URL  
NEXT_PUBLIC_SUPABASE_ANON_KEY # Supabase anonymous key
CRAWLER_API                   # External crawler service endpoint
CRAWLER_API_KEY               # Crawler authentication
CRON_AUTH_KEY                 # Internal cron job authentication
SUBMIT_AUTH_KEY               # Form submission authentication
```

**Optional Variables:**
```env
GOOGLE_TRACKING_ID            # Analytics tracking
GOOGLE_ADSENSE_URL           # Advertisement configuration  
CONTACT_US_EMAIL             # Support contact
```

## Internationalization

- 9 supported locales: en, jp, de, es, fr, pt, ru, cn, tw
- Route structure: `/[locale]/path`
- Translation files in `messages/[locale].json`
- Language configuration in `i18n.ts:4-50`
- Automatic locale detection and validation

## Key Integrations

**Supabase Database:**
- Client-side operations via `db/supabase/client.ts:7-12`
- Server-side operations use SSR adapter
- Type-safe queries with generated TypeScript types

**External Services:**
- Tap4 AI Crawler for automated content collection
- Vercel Cron for scheduled tasks (`/api/cron`)
- Google Analytics and AdSense integration