# UFO Files Watch: Next.js UAP Disclosure Tracker with AI Chat

UFO Files Watch is a Next.js 16 and TypeScript web app for people who want searchable, source-linked UFO and UAP government records in one place.

It is built for researchers, journalists, and curious readers who need practical tools like document pages, timeline views, cron-updated news, and an OpenAI-powered records assistant.

## Live Demo
- Production: https://ufofileswatch.com

<!-- Use absolute production URLs for README images (https://...), not relative paths. -->
![UFO Files Watch homepage preview](https://ufofileswatch.com/images/ufo-files-watch-hero.jpg)

## Why This Project Is Discoverable on GitHub
- Targets high-intent keywords such as UFO files, UAP disclosure tracker, Pentagon UFO documents, and government UAP records.
- Uses a clear App Router structure with dedicated SEO landing pages that map to common search queries.
- Documents runnable setup, environment variables, and deployment for fast contributor onboarding.
- Ships practical API examples for AI chat, scheduled news ingestion, and automated blog generation.

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Architecture](#architecture)
- [Learning Modules](#learning-modules)
- [Deployment](#deployment)
- [SEO and Performance](#seo-and-performance)
- [Screenshots](#screenshots)
- [Use Cases](#use-cases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Suggested GitHub Topics](#suggested-github-topics)
- [Links](#links)
- [License](#license)

## Features

### For Learners
- Explore a structured archive of UAP records with release dates, source labels, and status badges.
- Understand disclosure history through a dedicated timeline and searchable route-level content.
- Ask plain-language questions in the AI chat and receive evidence-first answers grounded in local record context.
- Compare official statements, news coverage, and public file summaries in a single site experience.

### For Developers
- Build on Next.js 16 App Router with TypeScript, React 19, and Tailwind CSS v4.
- Reuse API routes for chat streaming, news ingestion cron jobs, and AI-assisted blog generation.
- Extend structured SEO metadata with reusable helpers for canonical URLs, Open Graph, and robots rules.
- Integrate Neon PostgreSQL with Drizzle dependencies for dynamic news and blog content workflows.

## Tech Stack
- Frontend: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4
- Runtime/Platform: Node.js, Vercel, Next.js server/runtime APIs
- Analytics and Monitoring: Google Analytics (gtag), Vercel runtime logs
- Testing: ESLint-based static checks (no automated unit/integration tests configured yet)
- PWA: Not configured in the current codebase

## Quick Start

### Prerequisites
- Node.js 20+ and npm
- OpenAI API key, Neon PostgreSQL URL, and Newsdata.io API key

### Install and Run
```bash
npm install
npm run dev
```

Open http://localhost:3000

### Build and Validate
```bash
npm run lint
npm run build
npm run start
```

## Project Structure
```text
app/
  api/
    chat/route.ts
    cron/fetch-news/route.ts
    cron/generate-blog/route.ts
  files/[slug]/page.tsx
  news/page.tsx
  search/page.tsx
  timeline/page.tsx
  layout.tsx
  sitemap.ts
  robots.ts
components/
  ChatInterface.tsx
  FileCard.tsx
  Timeline.tsx
  JsonLd.tsx
data/
  uap-files.ts
  news.ts
  timeline.ts
  faqs.ts
lib/
  seo.ts
  ai-context.ts
  db.ts
  schema.ts
migrations/
  001_ufo_news.sql
  002_ufo_blog.sql
public/images/
  ufo-files-watch-hero.jpg
  uap-file-thumbnail.jpg
  timeline-thumbnail.jpg
```

## Environment Variables
Create a .env file in the project root:

```env
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
NEXT_PUBLIC_SITE_URL=https://ufofileswatch.com
DATABASE_URL=
NEWSDATA_API_KEY=
CRON_SECRET=
```

## Architecture
This project combines static content routes and dynamic API pipelines so users can browse curated UAP files, read recent coverage, and chat with an evidence-oriented assistant.

1. Static records and timeline data are loaded from local TypeScript data modules for fast page rendering.
2. Dynamic content pipelines fetch and persist UFO/UAP news and generated blog posts via scheduled cron routes.
3. The AI chat route streams responses through Vercel AI SDK and OpenAI using a constrained analyst persona.
4. SEO helpers generate route-specific metadata, canonical URLs, sitemap entries, robots config, and social previews.
5. Deployment on Vercel runs scheduled jobs, serves App Router pages, and applies security headers from vercel.json.

```text
User Browser
  -> Next.js App Router Pages (home, files, timeline, news, chat)
  -> API Routes
       -> /api/chat -> OpenAI via Vercel AI SDK with local AI context
       -> /api/cron/fetch-news -> Newsdata.io -> Neon PostgreSQL
       -> /api/cron/generate-blog -> OpenAI -> Neon PostgreSQL
  -> Shared SEO Layer (metadata, JSON-LD, sitemap, robots)
  -> Vercel Deployment + Scheduled Cron Jobs
```

## Learning Modules
- Building SEO-focused content sites with Next.js App Router and reusable metadata utilities.
- Designing an evidence-first AI chat experience with Vercel AI SDK and OpenAI.
- Implementing cron-driven content ingestion and generation workflows in server routes.
- Structuring UAP/UFO public-record datasets for search, filtering, and timeline storytelling.

## Deployment
Recommended deployment target: Vercel

```bash
npm install
npm run build
```

Production URL:
- https://ufofileswatch.com

## SEO and Performance
- Includes route-level metadata, canonical handling, and Open Graph/Twitter card support.
- Generates robots and sitemap output with static and dynamic route coverage.
- Implements JSON-LD support for WebSite, Organization, FAQPage, Article, and BreadcrumbList schemas.
- Uses modern image formats (AVIF/WebP) via Next.js image configuration.
- Prioritizes static content where possible for fast initial loads.
- Maps landing pages to high-intent UFO/UAP search patterns for discoverability.

## Screenshots
<!-- Use absolute production URLs for all screenshot images (https://...), not ./assets paths. -->

| Feature | Preview |
|--------|--------|
| Homepage hero and release discovery flow | ![](https://ufofileswatch.com/images/ufo-files-watch-hero.jpg) |
| Timeline and document preview cards | ![](https://ufofileswatch.com/images/timeline-thumbnail.jpg) |

## Use Cases
- Track newly released UAP files and related policy developments from multiple official channels.
- Build an SEO-first public records portal with AI-assisted exploration capabilities.
- Prototype AI-enhanced investigative workflows for niche research communities.
- Extend the platform with custom taxonomies, ingestion sources, and editorial pipelines.

## Roadmap
- [ ] Add automated test coverage for API routes and data transformations.
- [ ] Implement semantic/vector search across file summaries and blog content.
- [ ] Complete full mobile, accessibility, and Lighthouse QA hardening.
- [ ] Add contributor tooling for content moderation and source verification workflows.

## Contributing
Contributions are welcome.

1. Fork the repository
2. Create a feature branch: git checkout -b feature/your-feature
3. Commit your changes
4. Push to your branch
5. Open a pull request

## FAQ

### Is this a UFO evidence archive or a general news blog?
It is primarily a UFO/UAP records tracker with structured file pages, timeline entries, and source links. News and blog content support context, but the core experience is records-first.

### Does the AI chat answer from live web search?
No. The chat experience is grounded in the project context and configured model behavior. It is designed to summarize and explain available records, not act as a full web search engine.

### Can I run this without a database?
Core static pages can run, but news and blog automation features depend on a configured Neon PostgreSQL DATABASE_URL and related API keys.

### Which deployment setup is recommended for cron jobs?
Vercel is the intended target because the project includes vercel.json cron schedules and API route patterns aligned with Vercel serverless execution.

## Suggested GitHub Topics
Add these in repository settings for discoverability:
- ufo
- uap
- uap-disclosure
- nextjs
- typescript
- vercel
- openai
- public-records

## Links
- GitHub Organization: https://github.com/aisuretech/
- Website: https://ufofileswatch.com
- Contact: info@AISureTech.com

## License
ISC
