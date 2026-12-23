# Scout: AI Lead Generation Platform

Scout finds people who are already asking for what your business sells, scores every lead for fit, and drafts the outreach for you to review.

Paste a website URL. Scout learns the business, searches public conversations for buying intent, and delivers a ranked lead list with a ready-to-send reply, DM and email for each lead.

**Stack:** Next.js 16 · TypeScript · PostgreSQL (Drizzle ORM) · Kimi K3.1 Pro · CloudHike Auth, Jobs and Cloud Computers

---

## Why Scout

Finding customers manually means hours of scrolling Reddit, X and Google, guessing who is ready to buy, and writing every message from scratch. Scout automates the research and the first draft, and leaves the decision to send with you.

## Features

- **Business profiling.** Crawls your website and builds an ideal customer profile: product, pricing, competitors, pain points and keywords.
- **Intent-based lead search.** An AI agent plans 8 to 12 buyer-style queries and searches Reddit, Hacker News, Bluesky, GitHub issues and the open web.
- **Lead scoring.** Every post is qualified for buying intent and fit, then saved with a score, the reason it matched and the source link.
- **Contact enrichment.** Looks for a publicly shown email (post or bio, then the company's contact, about and team pages). Emails are never guessed.
- **Outreach drafts.** Generates a reply comment, a DM and, when an email exists, a cold email. Nothing is posted automatically.
- **Deep search.** Optionally runs a cloud browser where you are signed in to your own X, LinkedIn, Instagram, Reddit or Facebook, in read-only mode.
- **Schedules.** Pro users can run searches daily, on weekdays or weekly.
- **Plans and usage limits.** Free and Pro tiers with daily search quotas and a live usage meter.
- **Lead pipeline.** Track each lead as new, contacted and more from one dashboard.

## How it works

```
Website URL
   │
   ▼
Business profile (Kimi K3.1 Pro)
   │
   ▼
Query planning ──► Public search (Reddit, Hacker News, Bluesky, GitHub, web)
                          │
                          ▼
                 Lead qualification and fit score
                          │
                          ▼
              Email enrichment ──► Outreach drafts ──► Lead dashboard
```

## Privacy and safety

- Public data only in quick search. No social logins and no auto-posting.
- Deep search is read-only. The browser opens pages, scrolls and expands "show more" controls. It never follows, likes, replies, messages or submits anything, and never solves CAPTCHAs.
- Human in the loop. On a login wall, CAPTCHA or 2FA, the run pauses and asks you to take over.
- All API keys stay server-side.

## Quick start

**Requirements:** Node.js 20+, a PostgreSQL database, a CloudHike project (Auth) and a Moonshot (Kimi) API key.

```bash
npm install
cp .env.example .env.local     # add your keys
npm run db:push                # create the database tables
npm run dev                    # http://localhost:3000
```

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL`, `DIRECT_URL` | Yes | PostgreSQL connection strings |
| `AUTH_URL`, `AUTH_PUBLISHABLE_KEY`, `AUTH_SECRET_KEY` | Yes | CloudHike Auth |
| `KIMI_API_KEY`, `KIMI_BASE_URL`, `KIMI_MODEL` | Yes | Kimi K3.1 Pro |
| `TAVILY_API_KEY` | Optional | Better web search results |
| `HUNTER_API_KEY` | Optional | Extra email discovery |
| `COMPUTERS_API_URL`, `COMPUTERS_API_KEY` | Optional | Deep search with a cloud browser |
| `JOBS_API_URL`, `JOBS_API_KEY`, `APP_URL` | Production | Background jobs and schedules |

Never commit `.env.local`. It is already listed in `.gitignore`.

## Project structure

```
app/          Next.js App Router pages and API routes
components/   UI components (shadcn/ui)
db/           Drizzle schema and database client
lib/          Lead agent, business analysis, search and email helpers
drizzle/      Database migrations
```

## Deployment

1. Push the repository to GitHub.
2. Deploy it as a web app on CloudHike or Vercel.
3. Add the environment variables above, including `APP_URL` and the Jobs keys.
4. Add your production domain to the allowed sites in CloudHike Auth.

Locally, the agent runs in-process. In production it is handed to CloudHike Jobs, which also triggers schedules.

## Maintainer

**Keerthi** · Automation Keerthi
AI and automation for business. Open to collaboration and freelance work.
Connect with me on LinkedIn or open an issue on this repository.
