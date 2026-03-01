# AppToVideo — Execution Plan & Timeline

## Business Model Summary

- Type: Open-source tool with hosted SaaS premium tier
- Primary revenue: One-time purchases ($29 / $99 / $299)
- Secondary revenue: Enterprise white-label subscriptions
- Distribution: Organic-first (GitHub, HN, Reddit, Twitter)
- Build mode: In public, full transparency

## Budget Reality

- Near-zero cash outlay required
- API costs per coaching session: ~$0.50-2 (LLM scoring + Whisper transcription)
- Domain + hosting: ~$20/month
- GitHub: free
- Marketing: $0 (organic only, build in public)
- Total month 1 budget: under $200

## Team

- Rhino: engineering lead — pipeline build, repo setup, API integrations
- Brendo: distribution lead — Twitter/X, Reddit, community, build-in-public content
- McDee: advisor — strategy, infrastructure, introductions (not on the application)
- Logan (Whatnot / YC W20): advisory sounding board — YC navigation, founder video insights

---

## Timeline

### Week 1 — Build the Core

**Engineering (Rhino)**
- Set up GitHub repo (public from day 1)
- Implement basic clarity coaching pipeline:
  - Input: paste YC answers into form
  - Script generation: Claude API prompt → 60-second script/teleprompter
  - Recording: WebRTC browser recording or file upload
  - Transcription: Whisper API integration
  - Clarity scoring: LLM prompt pipeline → score + coaching feedback
  - Video processing: FFmpeg auto-cuts, audio cleanup
  - Output: clarity score + coached feedback + downloadable MP4
- Basic Next.js frontend (or simple HTML form — ship fast)
- README with clear setup instructions
- Demo video in README showing the tool working

**Distribution (Brendo)**
- Twitter/X account set up (@apptovideo or TBD)
- First tweet: "We're building an open-source tool that turns your YC application answers into a 60-second founder video. Day 1 of building in public."
- LinkedIn post: same story
- Start documenting the build publicly from day 1

**Deliverable by end of Week 1:**
- Working MVP that can produce a basic video from application text
- Public GitHub repo with README
- Landing page (can be simple)
- First 5-10 build-in-public posts live

---

### Week 2 — Launch & Signal Gathering

**Launch channels:**
- Hacker News: Show HN post — "Show HN: Open-source tool that turns your YC application answers into a 60-second video"
  - Post on a Tuesday or Wednesday morning (peak HN traffic)
  - Founder of the project should be in comments responding immediately
- Reddit:
  - r/ycombinator: "Built a free tool for the YC video — would love feedback"
  - r/startups: broader framing — "Free open-source tool for founder pitch videos"
  - r/SaaS: "Built this for ourselves, sharing it"
- Product Hunt: soft launch (save full PH launch for Week 4-6 when it's more polished)
- Indie Hackers: post in "What are you building?" thread

**Feedback collection:**
- Simple Tally or Typeform embedded in thank-you page
- Twitter DMs open — actively solicit feedback
- Discord server for early users (optional, low overhead)

**Metrics to track:**
- GitHub stars (target: 200+ by end of week 2)
- Videos generated
- Email captures
- HN upvotes and comments

---

### Week 3-4 — Iterate & Add Premium

**Based on feedback:**
- Add detailed coaching feedback (structure, pacing, filler words, specificity)
- Add teleprompter mode for in-browser recording
- Add auto-edit pipeline (silence detection, filler word removal, audio normalization, caption burn-in)
- Build hosted version with payment (Stripe)
- Add $29 Starter tier
- Application answer scoring (basic version)

**Distribution:**
- Daily build-in-public updates on Twitter
- Respond to every comment, DM, and email personally
- Start collecting testimonials and before/after comparisons
- Reach out to 5-10 YC applicants directly and offer free Pro access in exchange for feedback

**Target by end of Week 4:**
- 500+ GitHub stars
- 100+ videos generated
- First 10 paying customers
- 1-2 strong testimonials

---

### Month 2 — Apply to YC + Scale

**Week 5-6:**
- Polish the product based on real usage data
- Add Pro tier ($99) and YC Ready tier ($299)
- Build the YC application using the tool
- Collect usage statistics to include in application (X videos generated, Y paying customers, Z GitHub stars)

**Week 7-8 — YC Application**
- Submit YC S26 application
- Use AppToVideo to generate the application video (the meta moment)
- Document this publicly: "We're applying to YC using the tool we built to help people apply to YC"
- This tweet/post alone should drive significant traffic

**Ongoing:**
- Build in public every day — wins, losses, user feedback, iteration
- Track towards Product Hunt launch (full launch)
- Begin outreach to accelerators for enterprise tier
- Start building the email list for next batch cycle

---

## Key Milestones & Success Metrics

**Week 2:**
- HN front page (or top 10 on Show HN)
- 200+ GitHub stars
- 50+ videos generated

**Week 4:**
- 500+ GitHub stars
- 10+ paying customers
- 100+ videos generated

**Month 2:**
- 1,000+ GitHub stars
- 50+ paying customers
- 500+ videos generated
- YC application submitted

**Month 3 (if accepted):**
- YC interview prep in full swing
- Enterprise outreach to accelerators
- 2,000+ GitHub stars

**Month 3 (if not accepted):**
- Apply again next batch with better data
- Product is still a real business — keep building
- The build-in-public content has value regardless

---

## Risk Mitigation

**Risk: LLM/Whisper API costs spike**
- Mitigation: open-source version lets users provide own API keys; hosted version priced to absorb

**Risk: AI coaching feedback isn't specific or helpful enough**
- Mitigation: iterate on scoring prompts, collect user feedback on coaching quality, add rubric based on real YC partner guidance

**Risk: YC changes video requirements**
- Mitigation: tool is adaptable to any 60-90 second founder video format

**Risk: Competitor launches first**
- Mitigation: open-source moat; meta narrative is ours; first mover on HN

**Risk: Not enough applicant volume to sustain**
- Mitigation: expand to Techstars, a16z START, and other accelerators immediately; pitch video use case is universal

---

## The Build-in-Public Strategy

Building in public is not a nice-to-have — it IS the go-to-market strategy.

Every day of development is content. Every user story is content. Every rejection and pivot is content.

Brendo's job in month 1:
- 1-2 posts per day minimum (Twitter + LinkedIn)
- Format: "Day X of building AppToVideo: [what we shipped / learned / struggled with]"
- Engage with every reply
- Share metrics openly (stars, users, revenue)
- Tag relevant accounts (YC, founders, indie hackers)

Why this works:
- Builds an audience before the product is done
- Creates accountability (public commitment = shipping)
- Generates inbound press coverage
- Makes the YC application narrative richer
- Attracts early contributors to the open-source repo
