# Hermes — AI Business Operating System

An autonomous multi-agent AI system that runs 6 parallel revenue tracks for a digital consulting business. Hermes acts as the central brain — finding leads, drafting outreach, publishing content, and reporting results — while delegating specialized tasks to a roster of 9 subagents.

Built for **Next Star Strategies** (Lawrence, MA).

---

## What It Does

Hermes runs 24/7 on a VPS and manages two brands simultaneously:
- **Next Star Strategies** — web design, AI video, Meta ads, SEO, automation for NE small businesses
- **Ivone UGC** — Spanish/LATAM UGC creator outreach and Upwork automation

Every 4 hours it sends a digest to Telegram. Every morning it runs outreach. Every week it self-audits and proposes improvements.

---

## The 6 Revenue Tracks

| Track | Description | Mode | Daily Cap |
|-------|-------------|------|-----------|
| A — Bad Website Outreach | Finds NE businesses with no/weak websites, sends personalized audit emails | AUTO | 50 sends |
| B — Coach & Creator SDR | Finds coaches/creators 1k–100k audience, drafts outreach for approval | APPROVE | 30 drafts |
| C — Ivone UGC Gigs | Monitors Upwork/Collabstr/Billo for UGC gigs, auto-applies | AUTO | 30+ sends |
| D — PeguyUGC Brand Outreach | Finds brands via Meta Ad Library, drafts creator pitches | APPROVE | 20 drafts |
| E — Content Engine | Produces full week of content for 4 brands every Monday | BATCH | Weekly |
| F — Ivone Social + Funnel | 3 posts/day + weekly email nurture sequence | AUTO/APPROVE | 21 captions |

---

## The Agent Roster

| Agent | Role | Model |
|-------|------|-------|
| **Hermes** | Central orchestrator. Strategy, decisions, user comms | Claude Opus |
| **Jordan** | NE Facebook/LinkedIn group outreach. Spots buying signals | Claude Opus |
| **Alex** | Lead research from Notion + Google Places. Scores and ranks | OpenAI Codex |
| **Maya** | Instagram captions, email copy, content calendar | Claude Opus |
| **Sam** | Website mockups, logos, ad creatives, brand identity | Claude Opus |
| **Vince** | AI promo videos, Reels scripts, UGC content | Claude Opus |
| **Vonny** | Ivone UGC brand outreach, Upwork proposals, scripts | Claude Opus |
| **Dev** | n8n debugging, automation fixes, workflow health checks | OpenAI Codex |
| **Hunter** | Daily job search, resume scoring, auto-applies via Playwright | Claude Opus |

---

## Architecture

```
Telegram (approval channel)
       ↕
   Hermes (orchestrator)
       ↕
  ┌────┴────────────────────────────────┐
  │  Jordan  Alex  Maya  Sam  Vince  Vonny  Dev  Hunter
  └────┬────────────────────────────────┘
       ↕
  n8n (workflow automation — 26 active workflows)
       ↕
  Notion (lead database — all tracks log here)
       ↕
  Postiz (social scheduling — Instagram, Facebook, Threads)
```

---

## Cron Schedule

| Time | Job | Output |
|------|-----|--------|
| 1:00 AM | Track B Night Research | 30 coaches → Notion |
| 2:00 AM | Track A Night Pipeline | Notion leads + scrape |
| 3:00 AM | Track D Night Research | 30 UGC brands → Notion |
| 7:00 AM | Jordan Daily Outreach | Group scan + value posts |
| 8:00 AM | Track A Outreach | 20 website audit emails |
| 8:30 AM | Track C Upwork Scan | 15 gigs auto-applied |
| Every 4h | Ops Digest | 6-track status → Telegram |
| Every 4h | n8n Health Monitor | Errors → Telegram |
| Sunday 10 PM | Weekly Self-Optimize | Audit + SOUL update proposals |

---

## Tech Stack

- **AI:** Claude Opus 4.7 (via RouteAI) · OpenAI Codex
- **Automation:** n8n (26 workflows) · Hermes Agent SDK
- **Messaging:** Telegram Bot API · Slack API
- **Data:** Notion API · Google Places API · SerpAPI · Apify
- **Email:** Titan SMTP · Hunter.io · Prospeo.io
- **Publishing:** Postiz (Instagram, Facebook, Threads)
- **Runtime:** Linux VPS · Node.js · Docker

---

## Key Rules

- Never DM anyone without explicit user approval via Telegram
- Never exceed daily caps per track
- Never recontact a lead within 14 days
- Never guess email addresses — if confidence < 80, skip
- If SMTP bounce rate > 5% in one day: stop all sends immediately

---

Built by [Peguy Alusma](https://github.com/PeguyAlusma) · [Next Star Strategies](https://nextstarstrategies.com)
