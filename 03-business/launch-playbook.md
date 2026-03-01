# AppToVideo — Launch Playbook

*The tactical sequence. What goes out, in what order, to whom, and what we're measuring. Not narrative — operational.*

---

## The Philosophy in One Line

Tell the story first. See who leans in. Then build the house.

---

## Phase 0: Foundation (NOW — Before the Pitch)
**Owner: McDee**
**Status: In progress**

- [x] Build the repo with all supporting docs (concept, market, GTM, value ladder, pitches, competitive landscape)
- [x] Write The World — master narrative, living document
- [x] Build lean canvas — one-page strategic snapshot for the pitch
- [ ] Review all docs for v2 consistency (real video + coaching, not AI avatars)
- [ ] Prepare the pitch conversation for Brendan and Ryan

**Gate:** Pitch happens. Both boys are in. If only one, reassess roles. If neither, pause and revisit.

---

## Phase 1: Story Launch (Week 1 — Immediately After the Pitch)
**Owners: Brendan (content), McDee (strategy)**

### Landing Page
- [ ] Deploy a single-page site (HTML, Vercel)
- [ ] Content: the problem, the product vision (mockup/walkthrough, not working code), the meta angle, the team
- [ ] Email capture: "Get early access" — Mailchimp, ConvertKit, or simple form
- [ ] Link to GitHub repo
- [ ] No product. Just the story.

### GitHub Repo
- [ ] Make repo public
- [ ] Write a compelling README: problem statement, how it will work, demo placeholder (GIF or mockup), tech stack, roadmap, contributing guide
- [ ] Add docs/ folder with supporting material
- [ ] Add topics/tags: ai, ycombinator, startup, pitch-video, open-source, clarity-coach
- [ ] Pin to Brendan's and Ryan's profiles

### Build-in-Public — Day 1
- [ ] Brendan's first post: "Two brothers building an AI startup and applying to YC with it. Here's day 1."
- [ ] Platforms: Twitter/X, LinkedIn
- [ ] Daily cadence from here forward: 1-2 posts per day
- [ ] Format: "Day [X] of building AppToVideo: [what happened]"
- [ ] McDee amplifies from his own LinkedIn without being a founder

### Spring Batch Submission (March 13)
- [ ] Fill out the real YC Spring 2026 application
- [ ] Record the video without the tool — experience the pain firsthand
- [ ] Submit as a practice run
- [ ] Document what the process felt like (becomes content + informs the product)

**Measure:**
- Email signups from landing page
- GitHub stars in first 72 hours
- Social engagement (likes, replies, DMs, reposts)
- Any inbound "when can I use this?" messages

**Gate:** If signal is strong (50+ email signups, 100+ stars, meaningful engagement), proceed to Phase 2 at full speed. If quiet, iterate the story and landing page before building.

---

## Phase 2: Build (Weeks 2-4)
**Owners: Ryan (engineering), Brendan (content + testing)**

### MVP Sprint
- [ ] Ryan builds the core pipeline:
  - Next.js frontend with WebRTC for in-browser recording
  - Teleprompter UI overlay
  - Whisper integration for transcription
  - Claude/GPT-4 for script generation and clarity scoring
  - FFmpeg for auto-cuts, silence removal, audio normalization, caption burn-in
  - No auth for v1 — anonymous usage
- [ ] First working version: ugly and functional
- [ ] Internal testing: Brendan and Ryan use it on their own Spring batch experience

### Content Continues
- [ ] Daily build-in-public posts (Brendan)
- [ ] Share screenshots of the product in development
- [ ] Share the Spring batch submission story: "We applied to YC. Here's what the video felt like."
- [ ] Engage with YC-related threads on Reddit and Twitter

### Landing Page Update
- [ ] Replace mockup with real demo GIF or screen recording
- [ ] Add "the tool is live" messaging
- [ ] Keep email capture for waitlist if hosted version isn't ready yet

**Measure:**
- MVP functional: Y/N
- Time from start to first working version
- GitHub commits and velocity
- Continued email signups and social growth

---

## Phase 3: Launch (Weeks 3-5)
**Owners: Brendan (distribution), Ryan (product), McDee (strategy)**

### Open Source Launch
- [ ] Update README with real demo, real screenshots
- [ ] Self-hosting instructions complete and tested
- [ ] Docker setup if feasible
- [ ] Contributing guide ready

### Show HN
- [ ] Title: "Show HN: I built an open-source AI clarity coach for your YC application video"
- [ ] Post Tuesday or Wednesday, 8-9 AM ET
- [ ] Both founders in the thread answering every comment for 3-4 hours
- [ ] Meta angle in the first comment: "We're using this to apply to YC ourselves"
- [ ] Target: front page, 300+ upvotes

### Reddit
- [ ] r/ycombinator: "Built a free AI clarity coach for your YC application video — paste your answers, record yourself, get scored and coached"
- [ ] r/startups: broader framing about founder pitch videos
- [ ] r/SaaS: builder angle, share the process
- [ ] Each post customized. No copy-paste across subs.
- [ ] Engage every comment personally.

### Hosted Version
- [ ] Deploy hosted version (Vercel) for non-technical users
- [ ] Starter tier ($29) live
- [ ] Payment integration (Stripe)

**Measure:**
- HN upvotes and front page Y/N
- GitHub stars (target: 500+ by end of Phase 3)
- First external users (videos coached)
- First paying customer
- Reddit post engagement

---

## Phase 4: Traction (Weeks 4-7)
**Owners: All**

### Product Hunt
- [ ] Launch Tuesday or Wednesday, week 4-5
- [ ] 20-30 hunter supporters lined up in advance
- [ ] Headline: "Built our YC video clarity coach — and used it to apply to YC"
- [ ] Target: Top 5 of the day

### Logan Conversation
- [ ] McDee reaches out through family connection
- [ ] Show real product, real users, real metrics
- [ ] Ask: "Would you take 15 minutes to look at what they've built and give honest feedback?"
- [ ] Best case: ongoing advisor, application reviewer, listed as YC alumni connection
- [ ] Acceptable case: single conversation with insider feedback

### Pro Tier Launch
- [ ] Pro ($99) goes live with unlimited iterations, app scoring, advanced editing
- [ ] YC Ready ($299) goes live if alumni review pipeline is ready

### Iteration
- [ ] Real user feedback drives product improvements
- [ ] Track clarity score improvements across takes (this is the money metric)
- [ ] Collect user stories (with permission) for social proof

### Indie Hackers + LinkedIn Push
- [ ] Indie Hackers: "Building AppToVideo in public — first month recap"
- [ ] LinkedIn: long-form storytelling posts, international founder angle
- [ ] Newsletter/podcast outreach begins

**Measure:**
- Total videos coached (target: 500+ before S26 deadline)
- Paying customers
- Revenue
- GitHub stars (target: 1,000)
- User testimonials and stories
- Logan conversation: happened Y/N
- Product Hunt ranking

---

## Phase 5: The Application (Weeks 6-8)
**Owners: Brendan + Ryan (application), McDee (review)**

### YC S26 Application
- [ ] All written answers complete, polished, specific
- [ ] Metrics filled in with real numbers
- [ ] The 60-second video made with AppToVideo
- [ ] Logan reviews application and video before submission
- [ ] Submit

### The Meta Moment
- [ ] Document making the video with the tool
- [ ] Post: "We just applied to YC using our own tool. Here's the video."
- [ ] This is the viral moment. The tweet. The HN thread. The story's climax.

### Continue Building
- [ ] Product doesn't stop because the application is in
- [ ] Keep iterating, keep posting, keep growing
- [ ] Batch deadline campaigns for other founders applying to S26

**Measure:**
- Application submitted: Y/N
- Video made with AppToVideo: Y/N
- Viral moment engagement metrics
- Continued user growth

---

## Ongoing: The Engine

These never stop:

- **Daily build-in-public content** (Brendan) — Twitter, LinkedIn
- **Email list building** — every user who generates a video
- **Batch deadline campaigns** — 3x/year, 2-3 weeks before each deadline
- **Community engagement** — Reddit, HN, GitHub issues
- **User stories** — collect and publish (with permission)
- **Metrics transparency** — share openly, build trust

---

## Decision Points

| Signal | Response |
|--------|----------|
| Landing page gets 50+ signups in week 1 | Story works. Build fast. |
| Landing page gets <10 signups | Iterate the story. Test different angles. Don't build yet. |
| Show HN hits front page | Accelerate everything. This is the moment. |
| Show HN gets <50 upvotes | Revisit positioning. Try Reddit and Twitter angles. |
| First paying customer | Validate the value ladder. Double down on that tier. |
| Logan says yes to advising | Put it in the YC application. Amplify the signal. |
| Logan declines or is unavailable | Move forward without. The product and meta angle stand alone. |
| YC S26 interview invite | Prep like crazy. The story got them in the door. |
| YC S26 rejection | Apply again next batch. More users, more data, better story. |

---

## The Only Rule

Every action should either build the product or tell the story. Ideally both at the same time. If it does neither, cut it.
