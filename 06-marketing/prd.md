# Prompt: Product Requirements Document (PRD) for AppToVideo

Paste the following into Claude, GPT-4, or your preferred AI:

---

You are a senior product manager. Your job is to write a complete Product Requirements Document (PRD) for AppToVideo.

## Product Context

AppToVideo is an open-source AI tool that takes Y Combinator application text answers and generates a polished 60-second founder introduction video.

Core workflow:
- Founder pastes YC application answers
- AI generates a 60-second script optimized for YC evaluation
- Tool produces a professional video: AI voice narration + avatar or talking head + text overlays
- Founder downloads polished MP4

The product has:
- A free open-source version (self-hosted with own API keys)
- A hosted version with 3 paid tiers: $29 Starter, $99 Pro, $299 YC Ready

One engineer (Rhino) is building this. The PRD should be specific enough that he can build from it without constant clarification.

## PRD Request

Write a complete PRD with all of the following sections:

**1. Overview**
- Product summary (3-4 sentences)
- Problem statement
- Success metrics: what does a successful v1 look like in numbers (videos generated, GitHub stars, paying users, NPS)

**2. Target Users**
Define 3 primary personas:
- First-time founder applying to YC (non-technical, anxious)
- Technical founder applying to YC (can self-host, wants control)
- Non-native English speaker applying to YC (specific anxiety around spoken presentation)

For each persona: who they are, what they need, what their biggest fear is, and what success looks like for them.

**3. User Flow (step by step)**
Write the complete user flow for the primary use case (hosted version, free tier):
- Landing on the page
- Understanding what the product does
- Pasting in their application answers
- Reviewing/editing the generated script
- Choosing voice and style options
- Generating the video
- Previewing and downloading
- Being offered the paid upgrade

Write each step as: "User does X → System does Y → User sees Z"

**4. Features: Must Have (v1)**
List and describe each required feature for v1 MVP. For each:
- Feature name
- What it does
- Acceptance criteria (how Rhino knows it's done)
- Edge cases to handle

Must-haves to cover:
- Application answer input (text area, minimum/maximum length validation)
- Script generation (LLM prompt, output format, edit capability)
- Voice selection (at least 3 options)
- Video generation (avatar or voice-over-slides option)
- Preview player
- Download (MP4, correct format for YC upload)
- GitHub repo with self-hosting instructions

**5. Features: Should Have (v1.5)**
Features to ship within 30 days of MVP:
- Voice cloning (ElevenLabs 30-second sample)
- Application scoring (rubric + score display)
- Multiple video templates (talking head, slide-driven, hybrid)
- Stripe payment integration ($29 Starter)
- Email capture for free users

**6. Features: Nice to Have (v2+)**
Features for future consideration:
- Mock interview question generation
- Application answer rewriting (AI improves answers, not just scripts)
- White-label API for accelerators
- Batch generation (multiple script variations)
- LinkedIn integration (auto-share the video)

**7. Technical Requirements**
Specify:
- Frontend: Next.js, Tailwind, deployed on Vercel
- Backend: Node.js or Python, deployed on Railway or Fly.io
- APIs: ElevenLabs (voice), HeyGen (video), OpenAI or Claude (script), Stripe (payments)
- Storage: Cloudflare R2 or S3 for video output storage
- Auth: email-only for MVP (no full auth system until paid tier)
- Performance: video generation must complete within 3 minutes
- Output format: MP4, H.264, under 100MB, compatible with YC upload portal

**8. Non-Functional Requirements**
- Privacy: application answer text must not be stored after video is generated (or stored only with explicit opt-in)
- Data handling: no training on user data without explicit consent
- Uptime: hosted version should target 99% uptime during batch deadline periods
- Open-source: all core functionality must be self-hostable

**9. Out of Scope (v1)**
Explicitly list what is NOT being built for v1 (to prevent scope creep):
- Full user accounts/dashboard
- Team collaboration
- Scheduling or calendar features
- Integration with YC application portal
- Support for non-YC applications (v2+)

**10. Open Questions**
List the top 5 decisions that need to be made before or during development, and who decides:
- HeyGen vs. D-ID for avatar layer (Rhino decides after quality test)
- Claude vs. GPT-4 for script (Rhino decides based on output quality on 20 test inputs)
- Whether to add auth before payments (product decision)
- Self-hosting instructions: Docker vs. manual setup
- Video output quality settings vs. file size trade-off

Format the output as a clean, structured PRD document with section headers. Use bullet lists. Be specific enough that a single engineer can build from this document. No tables.
