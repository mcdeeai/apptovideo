# SIXTY SECONDS — Production Playbook

*How to pull it all together. From documents to finished film.*

---

## WHAT EXISTS RIGHT NOW

Before we build anything, here's the map:

| Document | What It Contains | Status |
|----------|-----------------|--------|
| `the-world.md` | The full narrative universe — characters, backstory, three career waves, Dedrekon, mcdee.ai, signal metaphor, story threads | Complete |
| `sixty-seconds-storyboard.md` | 42+ shots across 5 acts, ~3.5-4 min. Full image + video prompts, Folman fidelity scale, signal motif, Kaufman easter egg, Crowe coda, Linklater expanded table scene | Complete |
| `sixty-seconds-music.md` | 5 original pieces with AI gen prompts for Suno/Udio. Scene-by-scene music map. Musical DNA for all characters | Complete |
| `storytelling.md` | Original narrative doc (some sections need ClearTake rename) | Needs refresh |
| `execution-plan.md` | Business execution timeline (still references AppToVideo) | Needs refresh |

The creative foundation is solid. What follows is the production sequence — what to do, in what order, with which tools, what "done" looks like at each gate.

---

## THE FIVE PHASES

```
PHASE 1: LOCK THE CAST          (Days 1-2)
PHASE 2: FIND THE SOUND         (Days 2-4)
PHASE 3: SHOOT THE FILM         (Days 4-10)
PHASE 4: CUT IT TOGETHER        (Days 10-13)
PHASE 5: SHIP IT                (Day 14)
```

Two weeks. That's the sprint. Same energy as the boys building ClearTake before March 13. The film about the sprint IS a sprint.

---

## PHASE 1: LOCK THE CAST

**Goal:** Generate consistent character reference sheets so McDee, Brendan, and Ryan look like the same people across 42 shots.

**Why this is first:** Every shot downstream depends on character consistency. If the characters drift, the film falls apart. Lock the cast before you shoot a single frame.

### Step 1.1 — Generate Character Sheets

**Tool:** Lovart.ai or Weavy.ai (character consistency is their strength)

For each character (McDee, Brendan, Ryan), generate a multi-angle reference sheet using the prompts in `sixty-seconds-storyboard.md` Section 7.

What you're generating per character:
- Front view, 3/4 view, profile, back view
- Expression range (3-4 key expressions from the storyboard)
- One "in scene" test — drop the character into a kitchen-table composition and see if they hold

**Prompt source:** Storyboard Section 7 character sheets, verbatim. The prompts are ready to paste.

### Step 1.2 — Test Consistency

Generate 3-4 test scenes using the character sheets as reference:
- McDee alone at the kitchen table (Shot 1.3)
- All three at the table (Shot 6.1)
- Brendan close-up (Shot 6.6)
- Ryan close-up (Shot 6.7)

**Gate:** Can you tell it's the same three people across all test renders? If Ryan in 6.7 doesn't look like Ryan in 6.1, iterate on the reference sheet until he does. Don't move past this phase until the answer is yes.

### Step 1.3 — Lock and Archive

Create a `/characters` folder. Save the final reference sheets. These become the "casting photos" that every future generation references.

```
/characters/
  mcdee-reference-sheet.png
  brendan-reference-sheet.png
  ryan-reference-sheet.png
  test-kitchen-table-3shot.png
  test-mcdee-solo.png
```

**Phase 1 is done when:** Three characters are locked, tested in multi-person compositions, and archived as reference inputs.

---

## PHASE 2: FIND THE SOUND

**Goal:** Generate the musical spine — "The Table" theme first, then supporting pieces.

**Why this is second:** The Crowe principle says music does the emotional heavy lifting. If the theme works at solo piano, it works everywhere. If it doesn't, you'll fight the edit forever. Lock the sound before you animate.

### Step 2.1 — Generate "The Table" (Solo Piano — Use 1)

**Tool:** Suno or Udio

**Prompt:** From `sixty-seconds-music.md`, Song 1, Use 1 prompt. Paste it directly.

Generate 5-8 variations. You're listening for a 4-5 note piano figure that:
- Feels like 5:30 AM and a kitchen window
- Isn't sad, isn't happy — searching
- Could be played by a kid at a talent show
- Makes you want to hear it again

**The test:** Hum it after one listen. If you can, it's the one.

### Step 2.2 — Build Up to Uses 2 and 3

Once Use 1 is locked:
- **Use 2** (piano + bass + faint brush cymbal): Use the selected Use 1 melody as the seed. Add arrangement per the music doc prompt.
- **Use 3** (full arrangement — piano + warm guitar + bass + drums): Full build. This is the exhale. The moment the audience realizes they've been hearing fragments of this song the entire film.

### Step 2.3 — Generate Supporting Pieces

In parallel or after "The Table" is locked:

| Piece | Duration | Purpose | Priority |
|-------|----------|---------|----------|
| "Sprint" | 20-25s | Montage energy (Scene 7) | High — drives the whole build sequence |
| "Hendrix at the Ballpark" | 10s | Ryan's guitar cue (Shot 3.2) | Medium — can use a stock element if gen doesn't land |
| "Imagine the Keys" | 10s | Brendan's piano cue (Shot 3.3) | Medium — same |
| "Dawn Amber" | 15-20s | Crowe coda (Shot 9.3) | High — the last thing the audience hears before the title |

**Prompt source:** `sixty-seconds-music.md` has full Suno/Udio prompts for every piece at every use.

### Step 2.4 — Map and Trim

Lay out the music on a timeline (even a rough spreadsheet or DAW timeline):

```
0:00-0:12    "The Table" Use 1 (solo piano)
0:12-0:27    SILENCE (Scene 2) — one piano note at 0:24
0:27-0:49    Character cues (Hendrix 10s, Imagine 10s) + single piano note
0:49-1:04    Ambient hum (Scene 5)
1:04-1:59    "The Table" Use 2 (full table scene)
1:59-2:24    "Sprint" (Scene 7 montage)
2:24         SILENCE (hard cut)
2:24-2:46    Silence → piano returns → single note on submit click
2:46-3:11    "The Table" Use 3 (full arrangement)
3:11-3:30    "Dawn Amber" (Crowe coda)
3:30-3:36    One resolved piano note (title card)
```

Trim each piece to fit. This is the emotional architecture of the film — the music map from the storyboard made real.

**Phase 2 is done when:** "The Table" works at all three levels, "Sprint" has montage energy, "Dawn Amber" makes you feel something quiet, and the full timeline is mapped.

---

## PHASE 3: SHOOT THE FILM

**Goal:** Generate all 42+ shot images and video clips, act by act.

**Why this order matters:** Work front to back (Act I → Act V). Each act builds on visual language established in the one before it. The fidelity scale (Level 1 Memory → Level 2 Present → Level 3 Vision) needs to be consistent across the film, and the only way to calibrate it is to build sequentially.

### Tool Selection Per Shot Type

| Shot Type | Primary Tool | Why |
|-----------|-------------|-----|
| Establishing / environments | Google Gemini | Best at mood, lighting, atmosphere |
| Character-heavy (1-3 people) | Lovart.ai | Character consistency from reference sheets |
| Multi-character compositions | Weavy.ai | Complex scene layouts with interaction |
| Smooth camera moves | Google Veo | Cinematic pacing, push-ins, dollies |
| Facial expressions / close-ups | Kling | Emotion in faces — the stumble (6.3), the look (6.4) |
| Abstract / stylized | Seedance | The recursive shot (4.2), agents (5.2), audience (7.3) |

### The Process (Per Shot)

```
1. Open the storyboard to the shot
2. Copy the IMAGE PROMPT verbatim
3. Paste into the appropriate tool (see table above)
4. Add the character reference sheet as input (if characters are in the shot)
5. Generate 3-4 variants
6. Select the strongest
7. Use the selected image as the input frame for VIDEO generation
8. Copy the VIDEO PROMPT verbatim
9. Generate video clip (target 3-5 seconds)
10. Review: does it match the fidelity level? Does the signal motif land?
11. Save to /shots/[act]-[scene]-[shot]/ folder
```

### Act-by-Act Notes

**ACT I — THE SPARK (Shots 1.1-2.4, 8 shots)**
- Start here. These establish the visual language for the whole film.
- Shot 1.1 is the first thing the audience sees — get this right. The kitchen window pulse (signal motif) sets the tone.
- Shot 1.3 (McDee from behind) will be mirrored in 9.2 — save this composition EXACTLY.
- Shot 2.4 (the click) is the first close-up face. Calibrate here for all future close-ups.

**ACT I continued — THREE SONS (Shots 3.1-3.4, 4 shots)**
- FIDELITY SHIFT: Shots 3.1-3.3 are Level 1 (Memory). Rougher. Incomplete edges. This is the first time the audience sees the fidelity scale in action.
- Generate Level 1 variants alongside a Level 2 version of the same shot. If the audience can't feel the difference, the Level 1 isn't rough enough.

**ACT I continued — THE IDEA (Shots 4.1-4.3, 3 shots)**
- Shot 4.2 (the meta realization) is Level 3 — VISION quality. The sharpest image so far. The recursive frame-within-frame is the creative risk shot. Generate many variants.
- This shot is also where Seedance earns its keep. The animation of increasing detail as the recursion deepens is the visual thesis of the film.

**ACT II — THE PITCH (Shots 5.1-6.11, 14 shots)**
- The Kaufman easter egg is in 5.1: "sixty-seconds-storyboard.md" must be legible for exactly 2 seconds. Test this.
- Scene 6 (The Conversation) is 11 shots and the emotional core of the film. Spend the most time here.
- Shot 6.3 (the stumble) and 6.4 (the brothers' look) are the two hardest shots in the film. Both depend on subtle facial expression. Use Kling. Generate many variants.
- Shot 6.9 (the silence) must feel like 5 seconds of nothing happening — and be the most compelling shot in the scene. Static camera. No music swell. Just three people thinking.

**ACT III — THE SPRINT (Shots 7.1-7.5, 5 shots)**
- Fast-paced. Energy shift. "Sprint" music drives everything.
- Shot 7.2 (ugly → beautiful product evolution) transitions from Level 2 to Level 3 within a single shot. Generate each frame separately, then stitch.
- Shot 7.4 (the first stranger) is Level 3 — the most vivid rendering of ClearTake in the film. A stranger we've never seen, in a different city. She was going to skip the video entirely.
- Shot 7.5 → 8.1 transition: "Sprint" CUTS to DEAD SILENCE. This is the loudest moment in the film. Test this transition 10 times.

**ACT IV — THE VIDEO (Shots 8.1-8.4, 4 shots)**
- Shot 8.4 (the submit button) is THE single most detailed image in the entire film. Level 3 at maximum. The Folman principle at its peak. The signal motif at its peak.
- The ripple of amber from the click point — this is the radioman's final transmission. Get this right.

**ACT V — THE ECHO (Shots 9.1-9.4, 4 shots)**
- Shot 9.2 mirrors Shot 1.3. SAME angle. SAME kitchen. Three people where one sat before. Pull up the 1.3 reference and match it exactly.
- Shot 9.3 (Crowe coda) — McDee alone again, reading his phone, smiling. We never see what he sees. The room is amber. The piano catches the light. This is the emotional finish.
- Shot 9.4 (title card) — hand-drawn "SIXTY SECONDS" appearing stroke by stroke. Simple. Clean. The piano note resolves.

### File Structure

```
/production/
  /characters/           ← Phase 1 output
  /music/                ← Phase 2 output
  /shots/
    /act1-spark/
      /scene1-before-dawn/
        shot-1.1-house-exterior/
          variant-a.png
          variant-b.png
          selected.png
          video-clip.mp4
        shot-1.2-coffee-laptop/
        shot-1.3-mcdee-behind/
        shot-1.4-piano/
      /scene2-rabbit-hole/
      /scene3-three-sons/
      /scene4-idea-crystallizes/
    /act2-pitch/
    /act3-sprint/
    /act4-video/
    /act5-echo/
  /assembly/             ← Phase 4 output
  /final/                ← Phase 5 output
```

**Phase 3 is done when:** All 42+ shots have selected images and video clips at the correct fidelity levels, with signal motif verified at the 8 key moments.

---

## PHASE 4: CUT IT TOGETHER

**Goal:** Assemble all shots and music into a single continuous film.

### Tool Options

| Tool | Best For | Notes |
|------|----------|-------|
| **CapCut** (free) | Quick assembly, good transitions | Handles the cross-dissolves and hard cuts well. Good starting point. |
| **DaVinci Resolve** (free) | Professional grade, color grading | Full control over timing, transitions, audio. Steeper learning curve but worth it. |
| **Runway** | AI-assisted editing | If shots need extension, interpolation, or style transfer between clips |
| **Adobe Premiere** | Industry standard | If you have it, use it. Best audio timeline for the music layering. |

### Assembly Order

Don't cut the film in order. Cut it in emotional order:

**First pass — anchor shots (1 hour):**
1. Shot 1.3 (McDee alone) → Shot 9.2 (three at the table) → Shot 9.3 (McDee alone again, smiling). If these three shots in sequence make you feel something, the spine works.
2. Shot 8.4 (submit button) with the piano note. If the click lands, the climax works.
3. Shot 6.4 (brothers' look). If the glance feels private, the heart works.

**Second pass — act assembly (3-4 hours):**
Assemble each act as a standalone sequence with its music:
- Act I with "The Table" Use 1 → silence → character cues
- Act II with ambient → "The Table" Use 2
- Act III with "Sprint" → SILENCE
- Act IV in silence → piano returns → the click
- Act V with "The Table" Use 3 → "Dawn Amber" → resolved note

**Third pass — full timeline (2-3 hours):**
Stitch the five acts together. This is where the transitions between acts matter:
- Act I → II: McDee stands up (4.3) → war room (5.1). Energy shift.
- Act II → III: Three hands on table (6.11) → split-screen sprint (7.1). Hanging chord → "Sprint."
- Act III → IV: Calendar countdown (7.5) → recording setup (8.1). MUSIC CUTS TO SILENCE. Test this 10 times.
- Act IV → V: Submit click ripple (8.4) → confirmation screen (9.1). Piano note carries across.

### Timing Check

Target runtime: 3.5-4 minutes. If it runs long, the first place to trim is:
- Scene 7 (the sprint) — montage can always be tighter
- Shot 3.1 (youngest son) — already the briefest, but can be cut to 1.5 seconds

If it runs short, the first place to breathe is:
- Scene 6 (the conversation) — Linklater says let it breathe. Add a half-beat to the silence (6.9) or the stumble (6.3).

### The Signal Motif Check

Before locking the edit, watch the full film looking ONLY for the amber signal:

```
□ 1.1  — Kitchen window pulses warm? (the first signal)
□ 2.4  — Screen light shifts amber on recognition? (signal received)
□ 4.2  — Amber point at center of recursion? (signal at depth)
□ 5.3  — Amber travels the connection line? (signal relayed)
□ 6.11 — Sketched line between hands glows amber? (signal shared)
□ 7.4  — ClearTake interface has amber core? (signal reaches a stranger)
□ 8.4  — Amber ripple from submit click? (signal sent)
□ 9.3  — Whole room is amber? (the signal arrived)
```

If the amber thread connects opening to click to coda, the radioman is transmitting. If any checkpoint is missing, fix it before lock.

**Phase 4 is done when:** Full film plays at ~3.5-4 minutes, music syncs to picture, all four quality tests pass (brothers' look, silence after Sprint, Crowe coda smile, signal thread), and you've watched it three times without wanting to change anything.

---

## PHASE 5: SHIP IT

**Goal:** Export, optimize, publish.

### Export Specs

| Use | Format | Resolution | Notes |
|-----|--------|------------|-------|
| Primary (web) | MP4 / H.264 | 1920x1080 | ClearTake website, social |
| High-res archive | ProRes or DNxHR | 1920x1080 | Master file |
| Social clips | MP4 | 1080x1080 (square) or 1080x1920 (vertical) | Teaser clips for Twitter/X, TikTok, Instagram |
| YC submission | MP4 / H.264 | 1920x1080 | If the film itself becomes part of the application story |

### Teaser Clips (for build-in-public distribution)

Cut 3-5 standalone clips from the finished film:

1. **"Before Dawn"** (15s) — Shots 1.1-1.3. The hook. "A 60-year-old man. 5:30 AM. A kitchen table."
2. **"The Look"** (10s) — Shot 6.4. Just the brothers' glance. No context. Let people wonder.
3. **"Sixty Seconds"** (15s) — Shots 8.1-8.4. The recording, the takes, the click. The title moment.
4. **"The Signal"** (20s) — Amber supercut. Just the signal motif moments stitched together. The radioman's transmission.
5. **"Full Circle"** (15s) — Shot 1.3 → Shot 9.2 → Shot 9.3. Alone → together → alone (but different).

### Where It Lives

| Platform | Format | Caption Strategy |
|----------|--------|-----------------|
| ClearTake landing page | Full film, embedded | "The story behind the tool" |
| Twitter/X (@brendan's account) | Teaser clips → full film link | Build-in-public thread: "My dad woke up at 5:30 AM..." |
| YouTube | Full film, proper metadata | Title: "Sixty Seconds — A ClearTake Story" |
| YC application | Link or attachment | The meta play: the film about the tool, made with the tool (sort of) |
| Hacker News | Full film link | Launch day — the story IS the launch |

### The Meta Story

This is the part that makes the whole thing recursive:

The film tells the story of a father who built a case for his sons to start a company. The film itself is part of that case. The film was storyboarded using AI tools. The music was generated using AI. The images were generated using AI. A father with three deployed AI agents used those agents as part of the production pipeline.

**The film isn't just about ClearTake. The film IS ClearTake.** A tool that helps you say clearly what you already know — applied to the story of its own creation.

That's the Kaufman recursion. That's the easter egg. That's the pitch.

**Phase 5 is done when:** The film is live, the teaser clips are cut, and the first stranger watches it and feels something.

---

## DAILY SCHEDULE (If Sprinting in 14 Days)

| Day | Phase | What Gets Done |
|-----|-------|---------------|
| 1 | Cast | Generate character reference sheets (McDee, Brendan, Ryan) |
| 2 | Cast + Sound | Lock character sheets. Start "The Table" solo piano generation |
| 3 | Sound | Lock "The Table" Uses 1-3. Generate "Sprint," "Dawn Amber" |
| 4 | Sound + Shoot | Lock all music. Begin Act I shot generation |
| 5 | Shoot | Act I complete (15 shots). Begin Act II |
| 6 | Shoot | Act II: Scene 5 complete. Start Scene 6 (the big one) |
| 7 | Shoot | Scene 6 complete (11 shots — spend the time). Begin Act III |
| 8 | Shoot | Act III complete. Begin Act IV |
| 9 | Shoot | Act IV + Act V complete. All shots generated. |
| 10 | Cut | Anchor shots assembly. Three-shot spine test. |
| 11 | Cut | Full act assembly with music |
| 12 | Cut | Full timeline stitched. Signal motif check. Quality test. |
| 13 | Cut | Final revisions. Export. Teaser clips. |
| 14 | Ship | Publish. Thread. Launch. |

---

## WHAT COULD GO WRONG (And What to Do)

**Character consistency drifts across shots.**
→ Go back to Phase 1. Re-generate the problem character's reference sheet. Re-shoot the drifted shots. Don't try to fix it in post — fix the reference.

**"The Table" melody doesn't stick after one listen.**
→ Generate more. You might need 15-20 variants before the right 4-5 notes appear. The melody is the spine. Don't settle.

**The brothers' look (6.4) doesn't feel private.**
→ The expression tools aren't there yet. Options: try Kling with more specific emotion prompts, try generating the shot as a still with stronger composition and use minimal animation, or accept a slightly less dynamic version and let the editing rhythm carry the emotion.

**The silence after Sprint (7.5→8.1) doesn't land.**
→ The problem is usually that the silence isn't long enough, or there's visual noise filling it. Make the silence longer than comfortable. Make 8.1 visually still. The audience needs to feel the absence.

**Total runtime exceeds 4 minutes.**
→ Scene 7 (Sprint) is the compressible act. Montage can always be faster. Cut 7.3 (internet watching) to 2 seconds or remove it. Scene 3 (three sons) can lose half a second per shot. Don't touch Scene 6 — that's the movie.

**The whole thing feels like an AI slideshow instead of a film.**
→ Three fixes: (1) Camera movement. Every video clip needs subtle motion — push-in, drift, shift. Static frames feel like screenshots. (2) Timing variation. Not every shot should be 3-4 seconds. Mix 2s shots with 6s holds. Rhythm IS film. (3) The music. If the music is doing its job, the visuals just need to stay out of the way.

---

## ONE PAGE SUMMARY

You've got the screenplay, the storyboard, the music direction, the character sheets, the signal motif, and the director notes from Folman, Linklater, Kaufman, and Crowe. Everything creative is written down.

Now the job is manufacturing.

**Phase 1:** Lock three faces. **Phase 2:** Lock one melody. **Phase 3:** Generate 42 shots. **Phase 4:** Cut it together. **Phase 5:** Ship it.

Two weeks. One film. Same sprint the boys are running.

The radioman is transmitting. The signal is clear. Now send it.
