# AppToVideo — The Full Story

*A narrative document for storytelling feedback. Feed this to Claude and ask: "Review this for storytelling, narrative arc, emotional resonance, and persuasiveness. Where does it sing? Where does it fall flat? How would you tighten it?"*

---

## The Spark

It started with a YouTube video. Brett Malinowski showed an AI agent using browser control to build a full advertising agency for car dealerships in 45 minutes. Not a pitch deck. Not a concept. A working agency — brand guide, competitor research, ad creative, Meta Ads uploads, even cold outreach to 20 dealerships via Instagram DMs. All done by an AI controlling a browser visually.

That same week, Y Combinator published its 2026 Request for Startups. For the first time ever, they explicitly listed "AI-Native Agencies" as a category they want to fund. The thesis: agencies have always been capped by headcount. AI breaks that ceiling. Use AI internally, sell the finished output directly.

Two signals. Same week. That's not a coincidence. That's a window opening.

---

## The Brainstorm

The first instinct was to build an AI agency — pick a vertical (automotive, home services, med spas), automate the fulfillment, charge on outcomes instead of hours. But the conversation kept evolving:

- Why just ads? The real money is the full revenue pipeline: lead gen, lead response, appointment setting, CRM management, close support.
- Why pick one vertical? The bigger play might be selling the AI fulfillment engine TO agencies. 150,000+ agencies in the US alone, all terrified of AI, none of them building it themselves. Picks and shovels during a gold rush.
- Why limit it to agencies at all?

Then the idea pivoted completely.

---

## The Insight

Every year, roughly 40,000 founders apply to Y Combinator across four batches. The application has written questions, company details, traction metrics. Founders spend weeks perfecting those answers.

Then they hit the video requirement.

Record a 60-second video introducing yourself and your company. Simple, right?

It's the most feared part of the entire application.

Founders who can build incredible products, who write brilliant essays, who have legitimately world-changing ideas — they freeze when the camera turns on. They record 40 takes. They sound robotic. They look nervous. They hate every version. Some skip it entirely, tanking their chances.

And there is literally no tool that exists to help them. Zero. Nothing purpose-built for this exact problem.

---

## The Product

AppToVideo is an AI-powered clarity coach for YC application videos.

Not a video production tool. A clarity tool that happens to use video.

Here's how it works:

1. **Paste your application answers.** The AI generates an optimized 60-second script from what you've already written. You did the hard work — the tool extracts the story.

2. **Record yourself.** Webcam, phone, whatever. The tool has a teleprompter mode. Selfie-quality is fine. YC doesn't want polish — they want to understand what you do in 10 seconds.

3. **AI scores you on clarity, not production value.** Do I know what you're building? Do I know who it's for? Do I know why you're the one to build it? Could I explain your company to someone else after watching this once? Plus: filler word count, pacing, structure, specificity.

4. **Coach and iterate.** After each take, specific actionable feedback. "You spent 22 seconds on backstory — cut to 8." "14 filler words detected." "No traction numbers mentioned." "Lead with 'We built X and Y people use it' — not 'So my cofounder and I met at...'"

5. **Auto-edit and export.** AI cuts dead air, removes ums, normalizes audio, burns in captions, exports a clean 60-second MP4.

First take is always bad. Fifth take with AI coaching between each one is dramatically better. The compression from "40 takes over 3 days" to "5 takes in 30 minutes with coaching" — that's the product.

The core is free and open-source. Premium tiers add deeper coaching, auto-editing, and the real kicker: actual YC alumni who review your video and tell you what a partner would think.

---

## The Meta Narrative

Here's where it gets interesting.

Two brothers are building this. Brendo has the hustle — organic growth, content, community building. Rhino has the engineering — senior-level, Next.js, full-stack, ships fast. Together, they cover the two things YC actually evaluates: can you build it, and can you sell it.

They're going to build it in public. Every commit, every user, every setback — documented on Twitter, LinkedIn, Reddit, Hacker News. The build itself is the content.

And here's the line that writes itself:

**"We built an AI tool to help founders apply to YC. We're using it to apply to YC."**

That's not a gimmick. That's proof of work, market understanding, and resourcefulness compressed into one sentence.

Their application video? Made with their own tool. Coached by their own AI. Reviewed by a YC W20 alum who built a $3.7B company and happens to be a family friend.

---

## The People

**Brendo** — early twenties, learning the business game through action, not school. Already running organic growth campaigns, building Reddit presence, creating content. He doesn't have a resume. He has receipts.

**Rhino** — senior software engineer. Next.js, React, TypeScript, devops, security. The kind of builder who can take a concept to MVP in a weekend and production-grade in a month. He's the reason the demo will be real, not a mockup.

**Their dad** — 60 years old. Coast Guard veteran. Built companies during the early internet era. Was part of a nine-figure exit. Runs an AI consultancy now. He's not on the application. He's not taking equity. He's the guy in the corner of the gym who's seen a thousand fights — not throwing punches, but telling you where you're dropping your left hand.

**Logan** — founder of Whatnot, a live commerce marketplace valued at $3.7B+. YC Winter 2020 alum. Son of a close family friend. He's been through the exact process, knows the partners, and is willing to review the application and video before submission.

---

## The Market

- ~40,000 YC applicants per year across 4 batches
- 1.5% acceptance rate means massive anxiety, massive willingness to try anything that helps
- Zero existing tools purpose-built for YC video preparation
- Adjacent markets: any founder pitch video, investor updates, demo day presentations, accelerator applications globally
- The accelerator market itself: 7,000+ programs worldwide that could white-label this

Value ladder:
- **Free (open-source):** Script generation + basic AI scoring. Self-hostable.
- **Pro ($29-99):** Full coaching loop, auto-edit, unlimited takes
- **YC Ready ($299):** Everything + real YC alum video review
- **Enterprise:** White-label for accelerators and universities

The Hormozi math: the dream outcome is getting into YC ($500K investment + the most powerful network in tech). The perceived likelihood goes up with a better video. The time to produce it drops from days to 30 minutes. The effort drops from soul-crushing to guided. The price is free to $299 against a $500K outcome. The offer is so asymmetric that saying no requires active effort.

---

## The Timing

YC's Spring 2026 batch is accepting late applications right now. Summer 2026 applications open in a few months. The product can be built and have real users before the S26 deadline.

The AI stack is ready: LLMs for script generation and scoring, Whisper for transcription, FFmpeg for video processing, WebRTC for in-browser recording. None of this required novel research. It's integration and UX.

The build-in-public movement is at peak relevance. Founder Twitter, LinkedIn, and Reddit are hungry for authentic building stories. Two brothers with a meta-narrative building an AI startup is exactly the kind of story that spreads organically.

And the window matters. Once someone builds a good version of this, the niche is taken. First-mover in a defined, anxious, deadline-driven market is the whole game.

---

## The Downside

What's the actual downside?

API costs: ~$200/month. Timeline: 6-8 weeks of building. Nobody quits a job. Nobody signs anything they can't walk away from.

If nobody uses it: they built something real, shipped it publicly, documented the process, and have a portfolio piece that no job could give them.

If people use it but YC says no: they have a product with users, an audience of founders, and a brand in the startup community. That's a business with or without YC.

If YC says yes: $500K, the network, and a launchpad that compresses five years of relationship-building into three months.

The math is completely obvious. The only losing move is not swinging.

---

## The One-Liner

Two brothers. One builds it, one grows it. An AI tool that helps founders tell their story in 60 seconds. Built in public, applied to YC with their own product, reviewed by a $3.7B YC alum.

That's not a pitch. That's a story people tell other people.

---

*End of document. Ready for storytelling review.*
