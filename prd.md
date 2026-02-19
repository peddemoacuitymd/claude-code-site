# PRD: Claude Code ROI Calculator for PMs & PMMs

## Overview

A lightweight, interactive calculator embedded on the Claude Code landing page that shows product managers and product marketers how much time they'd save per week by using Claude Code. The goal is to convert skeptical non-technical buyers by making the ROI concrete and personal.

## Background

Our target buyer (see `persona.md`) is a PMM at a Series B SaaS company who uses ChatGPT daily but doesn't believe AI coding tools are relevant to her role. The persona research tells us that **clear ROI framing — time saved per week, content pieces shipped, fewer dependencies on eng** — is one of the top things that would change her mind.

A generic "save time with AI" pitch won't land. She needs to see her own numbers reflected back to her.

## Goals

1. Give the buyer a personalized, quantified reason to try Claude Code
2. Reframe Claude Code from "coding tool" to "time-saving tool for my actual job"
3. Capture lightweight intent data (optional email gate on results)
4. Reduce the perceived risk of trying something new by making the payoff obvious

## Non-Goals

- This is not a pricing calculator
- No account creation or login required
- No complex financial modeling (keep it simple and credible)

## User Flow

1. User lands on the calculator section (or standalone `/calculator` page)
2. Sees a short intro: "See how much time you'd get back each week"
3. Adjusts 5–6 sliders for time spent on common PMM tasks
4. Results update in real time — no submit button
5. Summary shows total hours saved, equivalent workdays reclaimed per month, and a plain-language takeaway
6. CTA below results: "Get those hours back" → install guide

## Inputs

Each input is a slider (0–10 hrs/week) with a default value based on typical PMM workload. Labels should use the buyer's language, not ours.

| Input | Default | Description |
|---|---|---|
| Competitive research & battle cards | 3 hrs | Time spent monitoring competitors, updating battle cards, pulling G2/analyst data |
| Landing page & website updates | 2 hrs | Time spent waiting on or coordinating with eng/design for page changes |
| Content repurposing & reformatting | 3 hrs | Turning one asset (case study, webinar, blog) into multiple formats for different channels |
| Launch materials & release notes | 2 hrs | Writing release notes, one-pagers, internal launch briefs, changelog entries |
| Data pulls & reporting | 1.5 hrs | Asking RevOps or analysts for numbers, manually pulling pipeline or content performance data |
| Sales enablement updates | 1.5 hrs | Refreshing objection-handling docs, updating enablement decks, creating new sales assets |

## Output

The results panel shows three numbers and a takeaway line:

- **Hours saved per week** — Sum of (each input × its efficiency multiplier)
- **Days reclaimed per month** — Hours saved × 4 weeks ÷ 8 hours
- **Fewer tickets/requests filed** — Estimated eng/design requests eliminated per week

### Efficiency multipliers

These represent the estimated percentage of time Claude Code saves on each task. Keep them conservative to stay credible.

| Task | Multiplier | Rationale |
|---|---|---|
| Competitive research & battle cards | 60% | Claude Code can pull and structure competitive data, generate formatted battle cards |
| Landing page & website updates | 80% | Direct edits to pages without eng involvement — near-total elimination of wait time |
| Content repurposing & reformatting | 65% | Automated reformatting across channels, still needs human review/polish |
| Launch materials & release notes | 70% | Generates from actual code changes, needs light editing |
| Data pulls & reporting | 50% | Can automate structured pulls, but some data still requires tool-specific access |
| Sales enablement updates | 55% | Can draft and update docs, but needs sales input on messaging nuance |

### Takeaway line (dynamic)

Based on total hours saved:

- **< 3 hrs:** "That's a free afternoon every week — enough to finally get ahead on that positioning project."
- **3–6 hrs:** "That's almost a full day back. Imagine what you'd do with an extra day every week."
- **6–10 hrs:** "You'd get back more than a full workday every week. That's a whole extra quarter of output over a year."
- **> 10 hrs:** "That's like adding a half-time team member — without the headcount request."

## Design & UX Requirements

- Inline on the main landing page (new section between ROI and CTA) or as a standalone `/calculator` page linked from the nav
- Sliders should feel modern, not like a janky form — smooth, responsive, accessible
- Results should animate/update in real time as sliders move
- Mobile-friendly — sliders should be thumb-draggable on touch devices
- Color palette should match existing site (amber accent `#d4763c`, dark navy `#1a1a2e`)
- No page reloads, no frameworks — vanilla HTML/CSS/JS to keep it lightweight

## Content & Tone

- Conversational, not salesy. She's skeptical — don't oversell
- Use her language: "battle cards," "launch brief," "one-pager," "pipeline," "enablement"
- Avoid: "agentic," "codebase," "terminal," "CLI," "developer workflow"
- Frame savings as time and autonomy, not cost reduction — she's not buying headcount, she's buying her own time back

## Optional: Email Capture

- After results display, show a subtle prompt: "Want a breakdown of these use cases? We'll send a 2-minute guide."
- Single email field, no other form fields
- Not required to see results — zero friction on the core experience
- Feeds into HubSpot via the existing API integration (see `.env` for credentials)

## Success Metrics

- **Primary:** Calculator interaction rate (% of page visitors who move at least one slider)
- **Secondary:** Click-through rate on the CTA below results
- **Tertiary:** Email capture conversion rate (if email gate is enabled)
- **Baseline to beat:** Current page CTA click-through rate without calculator

## Technical Notes

- Pure client-side — no backend needed for calculation
- All logic in vanilla JS, inline or in a single `<script>` tag
- HubSpot email capture (if built) uses the Forms API with the credentials in `.env`
- Should be a single section added to the existing `index.html` or a new `calculator.html` that shares the same styles
- Total implementation target: < 300 lines of HTML/CSS/JS

## Open Questions

1. Do we want the calculator on the main page or as a separate linked page?
2. Should the email capture be in v1 or deferred?
3. Do we want to A/B test the multipliers or start with the conservative defaults above?
4. Should results include a "share your results" link for internal evangelism (e.g., PMM sends to their manager)?
