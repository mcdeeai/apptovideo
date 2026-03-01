# Prompt: 90-Day MVP Roadmap for AppToVideo

Paste the following into Claude, GPT-4, or your preferred AI:

---

You are a technical product manager and startup advisor. Your job is to produce a detailed, realistic 90-day MVP roadmap for AppToVideo.

## Product Context

AppToVideo is an open-source AI tool that takes Y Combinator application text answers and generates a polished 60-second founder introduction video.

The pipeline:
- Input: founder pastes YC application answers into a form
- Script generation: LLM (Claude or GPT-4) generates a 60-second script
- Voice: ElevenLabs API generates narration
- Video: HeyGen or D-ID generates talking head / avatar video
- Assembly: FFmpeg combines voice, video, text overlays
- Output: downloadable MP4

The team:
- Rhino: the technical co-founder. Can build full-stack (Next.js, Python/Node backend, API integrations). One person.
- Brendo: distribution and growth. Not the builder.
- McDee (advisor): strategy, not hands-on-code

Constraints:
- Near-zero budget (API costs only)
- One engineer
- Must ship something usable within 7 days
- Must apply to YC S26 within roughly 60 days
- Needs real usage data (users, videos generated) to include in the YC application

Tech stack assumption:
- Next.js frontend
- Python or Node.js backend
- Deployed on Vercel (frontend) + Railway or Fly.io (backend)
- Stripe for payments (Starter tier at $29)
- GitHub (public repo, open-source)

## Roadmap Request

Produce a 90-day MVP roadmap structured as follows:

**Phase 1: Core MVP (Days 1-7)**

Goal: something a real founder can use to generate a video, publicly accessible, GitHub repo live

Specify:
- Exact features to build (be specific — not "build the video pipeline" but "ElevenLabs API integration returning MP3 output with error handling")
- Features explicitly NOT to build yet (and why)
- Day-by-day engineering priorities for week 1
- What "done" looks like at the end of day 7
- GitHub repo structure and README requirements
- Deployment target (Vercel + what backend?)

**Phase 2: Launch and Feedback (Days 8-21)**

Goal: real users generating real videos, feedback flowing, first iteration shipped

Specify:
- What to add based on expected feedback (voice options, template choices, editing the script)
- What to defer
- How to handle the first bugs and edge cases (application answers that are too short, too long, non-English)
- First payment integration (when to add Stripe and $29 tier)
- Metrics instrumentation: what to track from day 1

**Phase 3: Pro Features + YC Application Prep (Days 22-45)**

Goal: Pro tier live, application scoring built, voice cloning working, enough usage data for YC app

Specify:
- Voice cloning implementation (ElevenLabs voice cloning API)
- Application scoring rubric: how to build it, what data it uses, how to present the score to the user
- $99 Pro tier: what's gated, Stripe integration, upgrade flow
- What the YC application will show as evidence of traction (videos generated, paying users, GitHub stars)

**Phase 4: Polish and YC Ready Tier (Days 46-70)**

Goal: polished product, $299 YC Ready tier live, submitted YC application using AppToVideo

Specify:
- What polish means for this product (loading states, error messages, output quality consistency)
- YC Ready tier scope (what's realistically buildable in this phase vs. what requires manual effort)
- The YC application video generation: using AppToVideo on its own application
- Documentation, README, contributing guide for open-source contributions

**Phase 5: Post-Application Growth (Days 71-90)**

Goal: build toward next batch, collect traction data, improve conversion

Specify:
- Enterprise/white-label tier: when to start, what's needed
- Email nurture sequence (first touch to paid conversion)
- SEO / content strategy
- What a "successful 90-day outcome" looks like in concrete numbers

**For each phase, provide:**
- What to build (specific features, not categories)
- What to explicitly defer (and when it comes back)
- Engineering hours estimate (realistic for 1 developer)
- Risk: what could blow up this timeline and how to mitigate
- Key decision point: what you'll learn at the end of this phase that determines the next move

**Technology Decisions to Make**

Address each of the following explicitly with a recommendation:
- HeyGen vs. D-ID vs. Synthesia for the avatar layer (open-source tier vs. hosted tier)
- ElevenLabs vs. OpenAI TTS for voice (quality, cost, cloning capability)
- Claude vs. GPT-4 for script generation (quality, cost, API stability)
- Vercel + Railway vs. full Vercel vs. other deployment architecture
- Stripe for payments: implement from day 1 or after first 50 free users?
- Authentication: Clerk or just email capture for MVP?

Format the output as a clean document with phase headers and bullet lists. Be specific and realistic. One engineer, 90 days, near-zero budget. No tables.
