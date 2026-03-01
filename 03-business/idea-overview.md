# AppToVideo — Idea Overview

> **Note: This is the original v1 concept. It has been superseded by `concept.md` (v2), which pivots from AI-generated avatar/voice video to a clarity coaching tool where founders record real video of themselves. Retained for historical reference.**

## The Problem

Every year, tens of thousands of founders apply to Y Combinator. The application has two parts: written answers and a 60-second founder video.

The written answers are hard. Founders spend weeks on them. But the video? The video breaks people.

It's not that founders don't have a story. It's that being on camera is a completely different skill from writing, coding, or building a company. And nobody prepares you for it. No coach. No tool. No guide. Just "record a 60-second video of yourself" with the highest-stakes outcome of your career riding on it.

The result:
- Founders record 20-40 takes and still hate every version
- Non-native English speakers freeze up completely
- Solo founders have no one to help them film or give feedback
- Technical founders bury their story in jargon
- First-time founders look nervous, stiff, and unprepared
- Many applicants submit something embarrassing or skip it entirely

YC partners have publicly said a bad video won't kill a great application — but a great video can tip a borderline one. Nobody wants to be borderline.

The specific pain: **the input already exists** (the written answers) but the output (a professional video) requires skills most founders don't have.

---

## The Solution

AppToVideo is an open-source AI clarity coach that helps founders record a clear, compelling 60-second YC application video.

The workflow:
1. Founder pastes their YC application answers into the tool
2. AI generates a tight, narrative-driven 60-second script optimized for YC evaluation (usable as a teleprompter)
3. Founder records real video of themselves — webcam or phone, their face, their voice
4. AI scores the video for clarity (not polish) and provides specific coaching feedback
5. Founder re-records with coaching guidance — 5 iterations, not 40 blind takes
6. AI auto-edits the best take: cuts dead air, removes filler words, normalizes audio, burns captions
7. Founder downloads a clean MP4, ready to upload

What changes:
- Production time: days of re-recording → 30 minutes of coached practice
- Takes needed: 40 blind takes → 5 coached iterations
- Skill required: video editing, script writing → none (but you still record yourself — YC wants the real you)
- Cost: $0-2,000 (agency) → $0-29 (AppToVideo)
- Quality floor: widely variable → consistently clear and structured

The core is free and open-source. Premium tiers add detailed coaching, application scoring, and YC alumni video review.

---

## The Science / Tech

**Script Generation Layer**
- Large language models (Claude, GPT-4) analyze the application answers and extract the core narrative
- Custom prompt engineering trained on patterns from known successful YC applications
- Output: a 60-second script that covers — who you are, what you're building, why you, why now
- Script is editable and usable as a teleprompter during recording

**Transcription Layer**
- Whisper: fast, accurate speech-to-text from recorded video
- Enables all downstream analysis — filler word detection, pacing, structure checks
- Cost: near-zero per transcription
- Production-ready since 2023, accuracy continues to improve

**Clarity Scoring Layer**
- LLM analyzes transcript against YC evaluation criteria
- Scores: Do I know what you're building? Who it's for? Why you? What's working?
- Tactical feedback: filler word count, pacing analysis, structure check, specificity check
- Rubric built from publicly available YC partner feedback (Dalton Caldwell, Michael Seibel)
- Outputs a score + specific actionable coaching suggestions

**Video Processing Layer**
- FFmpeg: auto-cuts dead air, silence detection, filler word removal
- Audio cleanup: noise removal, level normalization
- Caption generation and burn-in
- Open-source video assembly, encoding, export
- Output: compressed MP4 under 100MB, optimized for YC upload requirements

**Recording Layer**
- WebRTC for in-browser recording (webcam)
- Phone upload support (record on iPhone, upload the file)
- Teleprompter UI overlay shows AI-generated script while recording
- No special equipment needed — selfie quality is fine

---

## Distribution Strategy

**The open-source model drives everything:**
- Free GitHub repo = zero-friction discovery
- Self-hosting option = zero trust barrier
- Community contributions = free development
- Stars = social proof that compounds

**The meta narrative is the marketing engine:**
- "Built this to apply to YC. Using it to apply to YC."
- This story is inherently newsworthy and shareable
- No competitor can claim it. It's permanently ours.

**Batch deadline urgency:**
- YC has 3 batch deadlines per year (October for W, February for Sp, April for S)
- Search volume and community anxiety spike 3-4 weeks before each deadline
- Built-in urgency window, three times a year, every year

**Build in public:**
- Document every day of development on Twitter/X and LinkedIn
- Share metrics openly (stars, users, revenue, rejections)
- Builds audience before product is done
- Makes YC application narrative richer with proof

**Channel priority:**
1. Hacker News (Show HN) — highest-density target audience
2. Reddit (r/ycombinator, r/startups) — highest-pain conversations
3. Twitter/X build-in-public — audience building and compounding
4. GitHub — trust, discovery, contributions
5. LinkedIn — international founders, ex-Big Tech going startup
6. Product Hunt — Week 4-6 polish launch
7. Indie Hackers — bootstrapper/builder community

---

## The Meta Angle (Unfair Narrative Advantage)

AppToVideo is not just a product that helps people apply to YC. It is itself applying to YC.

The application video for this YC application was generated using AppToVideo.

This creates a recursive proof of work that no other applicant or competitor can replicate:
- Demonstrates technical capability
- Demonstrates market understanding (we are the customer)
- Demonstrates resourcefulness (YC values this above almost everything)
- Creates a story that journalists, podcasters, and HN will cover without being asked

The meta angle is the product's most durable marketing asset.

---

## Adjacent Opportunities

Once established in the YC niche:
- Expand to Techstars, a16z START, Sequoia Arc, On Deck applications (same pain, different accelerators)
- Investor update videos (quarterly video reports to investors — recurring revenue opportunity)
- Pre-seed/seed pitch videos for founders raising their first round
- University pitch competitions and demo days
- Enterprise: white-label for accelerators and university entrepreneurship programs

The YC wedge is the sharpest, most specific, most urgent version of the problem. Win there first. Expand from a position of credibility.
