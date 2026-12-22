# Flow

An e-commerce content studio for Amazon, Noon, TikTok Shop and Shopify sellers in Egypt, and the platform that runs it. **[flow-agency-eg.com](https://flow-agency-eg.com)**

This is a case study. The source code is private.

![Flow home page](assets/home.jpg)

## Product

**The problem.** Marketplace sellers need photos, copy in two languages and account management, usually from different people.

**What it does.** Sellers find the studio on the public site, and each client follows their own work in a portal.

**Status.** The public site is live. I built the operations platform up to pre-launch.

## My role

Former co-founder and developer.

## Engineering

- A bilingual (English and Arabic, right-to-left) marketing site, with a new brand identity.
- Three portals on one platform: public site, internal operations dashboard and client portal.
- Client and task management, role-based access control, real-time chat, invoicing and expense tracking.
- Two AI pipelines: marketplace listings generated from spreadsheets with Gemini, and product photo cleanup.
- An in-app CMS, so site copy changes without a redeploy.

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> M[Marketing site]
  T[Agency team] --> O[Operations dashboard]
  C[Client] --> P[Client portal]
  M & O & P --> N[Next.js app]
  N --> S[(Supabase Postgres)]
  N --> G[Gemini]
```

## The challenge

Turning a single marketing site into a multi-tenant platform, with its own auth, permissions, billing and AI job queue, without a rewrite and without breaking the live site.

## Stack

Next.js · React · TypeScript · Tailwind CSS · Supabase · Gemini

![Flow pricing page](assets/pricing.jpg)
