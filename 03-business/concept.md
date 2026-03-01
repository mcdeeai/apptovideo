# AppToVideo — Full Product Concept (v2)

*Updated Feb 28, 2026 — refined from #yc-app session*

## One-Liner

"Practice your YC video until a stranger gets it in 10 seconds."

## What It Is

AppToVideo is an AI-powered clarity coach for YC application videos. Founders record real video of themselves, the AI analyzes it for clarity (not polish), scores it, and coaches them through iterations until their pitch is crystal clear.

Not a video production tool. A clarity tool that happens to use video.

## The Problem It Solves

Every year, tens of thousands of founders pour weeks into their YC application. They nail the written answers. Then they hit the video requirement and completely freeze:

- They don't know what to say or how to structure 60 seconds
- They record 40 takes and still hate all of them
- They don't know if their video matches what YC actually wants to see
- They have no one to give honest feedback
- They've never been on camera before
- Solo founders have nobody to help produce or review it
- Non-native English speakers have accent/language anxiety
- The deadline is tomorrow and they're about to skip the video entirely

The video is the most human, most judgment-laden part of the application. And it's the part with zero tooling support.

## Core Philosophy

**Clarity over polish.** YC doesn't want a video that looks good. They want a video where they understand what you do in 10 seconds. The entire product is built around this single truth.

## How It Works

### Step 1 — Input
- Paste your YC application answers into the tool
- AI generates a script/teleprompter optimized for YC's evaluation criteria
- Covers: what you're building, who it's for, why you, why now, traction
- Script is editable before recording

### Step 2 — Record (Real You)
- Record on webcam or phone, upload the raw file
- Your face, your voice, your energy
- Teleprompter mode available (shows AI-generated script while you record)
- Selfie-quality is fine

### Step 3 — AI Analysis & Scoring
The AI doesn't judge production quality. It scores **clarity:**

- Do I know what you're building? (Y/N, how many seconds did it take)
- Do I know who it's for? (Y/N)
- Do I know why you're the one to build it? (Y/N)
- Do I know what's already working? (Y/N)
- Could I explain your company to someone else after watching this once?

Plus tactical feedback:
- Filler word count (um, like, basically, so)
- Pacing analysis (rushing? dead air? over the 60-sec mark?)
- Structure check (did you cover problem/solution/traction/why you?)
- Specificity check (vague founder-speak vs concrete facts and numbers)

### Step 4 — Coach & Iterate
After each take, specific actionable feedback:

```
Overall: B+  (78/100)

✅ Strong: Clear problem statement, good energy
⚠️ Fix: You spent 22 seconds on backstory, cut to 8
⚠️ Fix: 14 filler words detected
❌ Missing: No traction numbers mentioned
❌ Missing: Went 23 seconds over the 60-sec limit

Top suggestion: Lead with "We built X and Y people 
use it" — not "So my cofounder and I met at..."
```

First take is always bad. Fifth take with AI coaching between each is dramatically better. That compression from "40 takes over 3 days" to "5 takes in 30 minutes with coaching" is the product.

### Step 5 — AI-Assisted Edit & Export
- Auto-cut dead air, ums, long pauses from your best take
- Audio cleanup: noise removal, level normalization
- Caption burn-in
- B-roll suggestions spliced between talking head segments (optional)
- Clean MP4 at YC's upload specs
- 60-second hard cap

## The Kicker: YC Alum Review Layer

The AI gets you from D to B+. A real YC alum gets you from B+ to A.

**Premium tier: actual YC alumni review your video and give feedback.**

Not a formal reference. A founder who's been through the exact process watches your 60 seconds and tells you what a partner would think.

- Recruit 10-20 YC alumni who each review a few videos a week
- Pay them or make it a give-back thing (plenty of alums love mentoring)
- The alumni network is massive and most remember how stressful the video was

**For our own application:** Logan (Whatnot, YC W20, $3.7B) reviews our video. That warm signal makes a partner lean in.

**This is the moat.** AI scoring is copyable. A network of YC alumni reviewers is not.

## Hormozi Objection Destruction

Every pain a founder has about the video, addressed:

- **"I don't know what to say"** → AI generates your script from your written answers. You already did the hard work.
- **"I'm awkward on camera"** → Practice loop with coaching. Fifth take is always 10x better than first.
- **"It takes forever to edit"** → AI auto-cuts and assembles. Minutes, not hours.
- **"I don't know what YC wants"** → Scoring rubric built on what partners actually look for: clarity, not polish.
- **"Professional video costs thousands"** → Free tier. Open source. Zero dollars.
- **"My setup looks terrible"** → Doesn't matter. YC wants authenticity. The tool optimizes for clarity, not production value.
- **"English isn't my first language"** → AI coaching helps structure your message. Accent doesn't matter, clarity does.
- **"I'm solo, nobody to help"** → That's who this is for. One person, one browser, one video.
- **"I recorded 30 takes and hate them all"** → AI picks your best segments, coaches specific fixes. Iterate in minutes.
- **"Deadline is tomorrow"** → Paste answers, record, get coached, export. 30 minutes.
- **"I was going to skip the video"** → Partners say it's one of the most important parts. Now there's no reason to skip.

Stack all of these on the landing page. The offer becomes: "Why would you NOT use this?"

## Tech Stack (Revised)

**AI Layer (the leverage):**
- Claude or GPT-4 — script generation, clarity scoring, coaching feedback
- Whisper — transcription of recorded video for analysis
- Custom scoring model trained on YC partner feedback patterns

**Video Processing:**
- FFmpeg — auto-cuts, silence detection, assembly, export
- Audio cleanup (noise removal, normalization)
- Caption generation and burn-in
- Webcam/phone upload handling

**Frontend:**
- Next.js
- WebRTC for in-browser recording
- Teleprompter UI overlay

**What We Don't Need (cuts weeks off build):**
- ~~HeyGen/Synthesia~~ (no avatars, real founders only)
- ~~Runway ML~~ (no AI-generated b-roll for MVP)
- ~~ElevenLabs~~ (no AI voice, your voice only)
- ~~Voice cloning~~ (Phase 2 at best)
- ~~User accounts/auth~~ (let people use it anonymously first)

## Value Ladder

- **Free (OSS):** Script gen + record + basic AI score. Self-hostable.
- **Pro ($29-99):** Full coaching loop, detailed scoring, auto-edit, unlimited takes
- **YC Ready ($299):** Everything + real YC alum video review + feedback
- **Enterprise/White-label:** For accelerators, incubators, university programs

## Open Source Strategy

- Core script gen + basic scoring is free and open on GitHub
- Self-hostable with your own API keys
- Premium hosted version = no setup friction + better models + alum reviews
- Drives GitHub stars, HN front page, credibility

## The Meta Angle

We built an AI tool to help founders apply to YC. We used it to apply to YC. Our video was coached by a YC W20 founder who built a $3.7B company.

That's not a gimmick. That's proof of work, market understanding, and resourcefulness in one move.

## Distribution

- GitHub (clean README + demo GIF → trending)
- Hacker News Show HN (designed for front page)
- Reddit: r/startups, r/ycombinator, r/SaaS
- X/Twitter: build-in-public daily posts
- Product Hunt launch
- LinkedIn: founder content
- Indie Hackers
- YC alumni Slack/Discord communities
- "Made with AppToVideo" watermark on free tier = organic spread

## Key People

- **Brendo + Rhino** — co-founders on the application. Own it completely.
- **McDee** — behind the curtain. Advisor, infrastructure, strategic guidance, capital.
- **Logan (Whatnot, YC W20)** — warm connection through Bobbi. Alum reviewer, advisor, potential intro to YC partners.

## Timeline

- Spring 2026 late apps still open (decisions ~March 13) — submit as practice
- **Real target: Summer 2026 (S26)** — gives March-April to build, get users, get data
- This weekend: MVP sprint (Rhino = pipeline, Brendo = landing page + first social push)

## What Success Looks Like

- 1,000 GitHub stars in first 30 days
- 500+ videos scored before YC S26 deadline
- Featured on HN front page (Show HN)
- YC partners aware of the tool before applications close
- Logan reviews our video and gives the nod
- Accepted to YC S26
