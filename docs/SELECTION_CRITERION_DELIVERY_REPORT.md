# Selection Criterion Lesson — Delivery Report

**Project:** IAV Media Enhancement Proof-of-Concept
**Prepared for:** HOELT and TCS iON
**Date:** 2026-11-27 (revised 2026-12-03)
**Status:** Final
**Version:** 3.0

---

**How to read this document.** Section 1 is the summary — what was
delivered, what it cost, what it took. A first-time reader who only
needs the top line can stop after Section 1. Sections 2 through 8
build the full picture from scratch: Section 2 explains the
terminology and the four models used, Section 3 walks through one
concrete example end to end, Section 4 records every alternative
that was tested and why it was rejected, Section 5 is new to this
revision — it lists the cost-reduction levers, accuracy-improvement
levers, and model options available at each step of the pipeline,
Section 6 is the technical architecture, Section 7 explains how
billing works in plain terms, and Section 8 is reference material.
No prior knowledge of the pipeline or of generative-media models is
assumed.

---

## Section 1 — Solution Overview

### 1.1 Purpose

This report records the production and delivery of a long-form
educational video on the **Selection Criterion** topic, produced for
the TCS iON concept-video syllabus. It documents the pipeline that
was used, the models that generated the output, the measured cost
and runtime of each resolution delivered, the quality attributes
that were verified against the output, and the cost / accuracy /
model-choice levers available for scaling the approach to further
lessons.

### 1.2 Deliverables

The following artifacts were produced on 2026-11-27 and submitted
alongside this report:

| Deliverable | Format | Duration | File Size |
|---|---|---|---|
| Final lesson, standard resolution | MP4 (H.264) | 9 min 10 s | 30.5 MB |
| Final lesson, high resolution | MP4 (H.264) | 9 min 12 s | 54.7 MB |
| Per-segment clips, standard resolution | 11 MP4 files | 37 s – 66 s each | 1.5 MB – 6.0 MB each |
| Per-segment clips, high resolution | 11 MP4 files | 37 s – 66 s each | 2.4 MB – 12.7 MB each |

### 1.3 Output Specifications

| Attribute | Standard Resolution | High Resolution |
|---|---|---|
| Frame size | 1280 x 720 | 1920 x 1080 |
| Video codec | H.264 | H.264 |
| Audio codec | AAC | AAC |
| Container | MP4 | MP4 |
| Narration voice | "Kore" (Gemini TTS preset) | "Kore" (identical) |
| Content segments | 11 | 11 |
| Beats | 36 | 36 |
| Sub-shots across lesson | 97 | 97 |

### 1.4 Content Composition

The lesson is organized into 11 content segments that follow a
pedagogical arc appropriate for an examination-context concept
video:

1. Selection in everyday life.
2. Goal, option, criterion.
3. Need and constraints.
4. Essential and desirable criteria.
5. Hard and soft criteria.
6. Priorities and trade-offs.
7. A structured selection process.
8. Life crossroads (big decisions).
9. Common decision mistakes.
10. Post-selection metrics.
11. Recap: choose, measure, improve.

A per-segment breakdown of beats and sub-shots is in Section 2.5.

### 1.5 Models and Services Used (summary)

A plain-language explanation of what each model does and why it was
chosen is in Section 2.3. The brief reference:

| Model Identifier | Vendor | Role in Pipeline | Calls per Lesson |
|---|---|---|---|
| `gemini-omni-1.2-flash` (edit mode) | Google Vertex AI | Element-level animation of each sub-shot | 56 |
| `gemini-omni-1.2-flash` (text-to-video mode) | Google Vertex AI | Cinematic realistic beats | 5 |
| `gemini-3-pro-image` (Nano Banana Pro) | Google Vertex AI | On-screen infographic rendering: 31 fresh beat-start slides + 56 edited "after-state" slides + 5 "keep exactly" edits for chain continuity under static holds | 92 |
| `gemini-2.5-flash-preview-tts` (voice: "Kore") | Google Vertex AI | Narration audio generation | 97 |

All model calls were made against the project's own Vertex AI
tenancy; no third-party media service was involved in any part of
the production.

### 1.6 Cost Summary

Costs below were computed from the measured call counts above
against Google's published Vertex AI rates, verified on 2026-11-25.
INR figures use the prevailing exchange rate of ₹92 per USD. The
full explanation of how each line item is billed is in Section 7.

**Note on Omni billing.** Gemini Omni is billed per 10-second video
clip returned, regardless of how much of each clip is used in the
final cut. The 56 element-animation calls and 5 realistic calls
produce a combined **610 seconds of billed Omni output**. The
pipeline trims each edit clip to the length of its sentence of
narration (typically 3–8 seconds), so approximately 330 seconds of
the billed output appears in the finished lesson. The remaining
~220 seconds of the 9-minute lesson is composed of Nano Banana Pro
slides shown with fade-in or held static — these carry no Omni cost
at all. Section 5.1 describes the engineering path to recover most
of the billed-vs-used waste. All figures below reflect what is
actually billed today.

**Standard resolution (720 p):**

| Line Item | Quantity | Unit Rate | Amount (USD) | Amount (INR) |
|---|---:|---|---:|---:|
| Omni video — element animation | 56 calls × 10 s = 560 s | USD 0.07 / s | 39.20 | ₹3,606 |
| Omni video — realistic beats | 5 calls × 10 s = 50 s | USD 0.07 / s | 3.50 | ₹322 |
| Nano Banana Pro images | 92 images (~1,120 image-out tokens each) | USD 120 / 1M image-out tokens | ~12.40 | ~₹1,141 |
| Gemini TTS narration | 97 calls (~12,500 audio-out tokens) | USD 10 / 1M audio-out tokens | ~0.13 | ~₹12 |
| **Total per lesson** | | | **~55.25** | **~₹5,083** |

**High resolution (1080 p):**

| Line Item | Quantity | Unit Rate | Amount (USD) | Amount (INR) |
|---|---:|---|---:|---:|
| Omni video — element animation | 560 s | USD 0.15 / s | 84.00 | ₹7,728 |
| Omni video — realistic beats | 50 s | USD 0.15 / s | 7.50 | ₹690 |
| Nano Banana Pro images | 92 images | USD 120 / 1M image-out tokens | ~12.40 | ~₹1,141 |
| Gemini TTS narration | 97 calls | USD 10 / 1M audio-out tokens | ~0.13 | ~₹12 |
| **Total per lesson** | | | **~104.03** | **~₹9,571** |

**Normalized cost (per minute of finished lesson):**

| Resolution | USD per minute | INR per minute |
|---|---:|---:|
| 720 p | ~6.00 | ~₹554 |
| 1080 p | ~11.35 | ~₹1,044 |

### 1.7 Production Time

Measured end-to-end for the two resolutions delivered:

| Metric | Standard Resolution | High Resolution |
|---|---:|---:|
| End-to-end wall-clock, start to final file | 94 min | 105 min |
| Average per segment | 8 min 35 s | 9 min 31 s |
| Operator attention required during render | None | None |

### 1.8 Quality Attributes

- **Narration synchronization.** Every sentence of narration is
  tied to a dedicated visual sub-shot with explicit leading and
  trailing silence, producing frame-accurate alignment between what
  is spoken and what is shown.
- **On-screen text accuracy.** All titles, section headers, labels,
  and numerical values on infographic beats were human-verified
  across all 11 segments. No spelling or rendering defects.
- **Element-level animation.** Infographic content enters the frame
  with discrete element motion rather than static-image
  presentation.
- **Audio quality.** Narration is in studio-clarity synthetic voice
  (preset "Kore"), consistent across all segments.
- **Video continuity.** Final concatenation of the 11 segments
  succeeded as a stream-copy operation with no re-encoding.
- **Duration fidelity.** Each delivered final-lesson duration was
  within 1.5 seconds of the sum of its segment durations.

### 1.9 Reproducibility and Scaling Characteristics

The production is fully reproducible. A new engineer with repository
access and the project's Vertex AI credentials can rerun either
resolution with a single command and obtain output of the same
quality against the same cost table.

To produce a second lesson on a different topic at the same quality
level, the following work is required:

| Activity | Estimate |
|---|---|
| Authoring: write the 11 segment plans (currently a human task — see Section 5.4 for the automation option) | Approximately one day of human effort per lesson for a first draft |
| Rendering: execute the pipeline | Same cost and wall-clock as reported above |
| Review: watch the output and flag any segments for regeneration | Human review time, typically under two hours |
| Revision: regenerate any flagged segment | One command, minutes of operator time, cost prorated |

---

## Section 2 — How the Lesson is Structured

This section introduces the vocabulary used throughout the
remainder of the report and the four models that produce every
piece of the lesson. It assumes no prior familiarity.

### 2.1 The Hierarchy: Lesson → Segments → Beats → Sub-shots

The delivered lesson is a single MP4 video file that is nine minutes
long. Internally, it is built in four nested layers.

- **Layer 1 — Lesson.** One MP4 file. 9 minutes 10 seconds.
- **Layer 2 — Segments.** The lesson is 11 smaller MP4 files played
  end-to-end. Each file is a **segment**. Segments are roughly 40–65
  seconds long and each covers one topic within the broader subject.
- **Layer 3 — Beats.** Each segment is composed of 2 to 4 conceptual
  sub-topics called **beats**. A beat is a single visual idea on
  screen while 2 to 4 sentences are spoken over it. The whole lesson
  contains 36 beats.
- **Layer 4 — Sub-shots.** Each beat is composed of 2 to 8 atomic
  units called **sub-shots**. A sub-shot is one sentence of
  narration paired with the exact visual that should appear while
  that sentence is spoken. Sub-shots are typically 3–8 seconds long.
  The whole lesson contains 97 sub-shots.

```
LESSON (9 min 10 s, 1 MP4 file)
  |
  |-- Segment 1  (37 s)  --  3 beats  --  6 sub-shots
  |-- Segment 2  (42 s)  --  3 beats  -- 10 sub-shots
  |-- Segment 3  (47 s)  --  3 beats  --  9 sub-shots
  |-- Segment 4  (66 s)  --  4 beats  --  8 sub-shots
  |-- Segment 5  (56 s)  --  3 beats  --  8 sub-shots
  |-- Segment 6  (45 s)  --  4 beats  --  8 sub-shots
  |-- Segment 7  (56 s)  --  4 beats  -- 11 sub-shots
  |-- Segment 8  (50 s)  --  4 beats  --  8 sub-shots
  |-- Segment 9  (55 s)  --  2 beats  --  9 sub-shots
  |-- Segment 10 (57 s)  --  4 beats  -- 10 sub-shots
  |-- Segment 11 (38 s)  --  2 beats  -- 10 sub-shots
                           ---------      -----------
                           36 beats       97 sub-shots
```

**Why the content is decomposed this finely.** The sub-shot is the
unit of synchronization between what is spoken and what is seen on
screen. Earlier iterations of the pipeline used larger units —
whole segments, then whole beats — and the narration repeatedly
drifted out of sync with the visuals (an on-screen label would
appear a second before or after the narration mentioned it). The
sub-shot = one sentence rule fixed that. Section 4.3 records the
full iteration history.

### 2.2 The Four Kinds of Sub-shot

A sub-shot carries one of four kinds, each produced by a different
combination of models. The 97 sub-shots in the delivered lesson
break down as follows:

| Sub-shot kind | Count | What appears on screen | Models involved |
|---|---:|---|---|
| **Beat-start fade-in** | 31 | A new infographic slide fades in from white, then holds steady while the sentence is spoken | TTS + Nano Banana Pro (generate) |
| **Omni-animate (intra-beat)** | 56 | The previous slide, now animated with a new element entering (card slides in, bar grows, label appears) | TTS + Nano Banana Pro (edit) + Gemini Omni (edit mode) |
| **Static-hold (intra-beat)** | 5 | The previous frame, held still while the sentence completes the thought | TTS + Nano Banana Pro ("keep exactly" pass-through) |
| **Omni-realistic** | 5 | A cinematic realistic shot (e.g. a person at a decision point, a park path at golden hour) | TTS + Gemini Omni (text-to-video mode) |

### 2.3 The Four Models in Plain Language

Every step of the pipeline is handled by one of four components.
Three are AI models from Google, accessed through Google Cloud's
**Vertex AI** platform. The fourth is a free, non-AI tool.

- **Model 1 — Nano Banana Pro (`gemini-3-pro-image`).** An image
  generator. Given a text description of an image, it returns a
  PNG. It also has an edit mode: given an existing image and a
  change instruction, it returns the modified image. Chosen
  because it is the only model in its family that reliably renders
  on-screen text without spelling errors. Priced by output tokens
  at USD 120 per million; each image ≈ 1,120 tokens, so one image
  costs about USD 0.135.
- **Model 2 — Gemini Omni 1.2 Flash (`gemini-omni-1.2-flash`).** A
  video generator. Every clip it returns is exactly 10 seconds
  long. Used in two modes: edit (image + motion description → 10-s
  animated video) and text-to-video (text prompt → 10-s realistic
  video). Priced by output second at USD 0.07 at 720p or USD 0.15
  at 1080p; every call is billed as 10 seconds regardless of how
  much of the clip is actually used.
- **Model 3 — Gemini TTS Flash
  (`gemini-2.5-flash-preview-tts`).** A text-to-speech model.
  Given a sentence of text and a named voice preset ("Kore" was
  used for this lesson), returns a WAV audio clip of the sentence
  spoken in that voice. Priced by output audio tokens at USD 10
  per million; one typical sentence costs approximately USD 0.001.
- **Tool 4 — ffmpeg.** A free, open-source command-line tool for
  manipulating audio and video files. Runs on the local server at
  no per-use cost. Used throughout the pipeline for trimming
  videos, adding silence to audio, muxing audio and video into
  MP4, concatenating multiple MP4 files, and reading file
  metadata.

### 2.4 Anatomy of a Plan File (the Pipeline's Input)

The entire pipeline runs off a set of **plan files** — one Python
file per segment — written by a human author (see Section 5.4 for
the automation option). Each plan declares the segment's sub-shots
in order. A single sub-shot entry looks like this (actual excerpt
from Segment 10, Beat 1):

```
SubShot(
  kind = "infographic",
  is_beat_start = True,
  narration = "A good selection decision doesn't end when you
               pick -- it ends when you check.",
  slide = "Title at top in bold dark navy sans-serif: 'SET
           EXPECTATIONS BEFORE CHOOSING'. Centre: a simple
           dashboard panel outline containing three empty
           placeholder slots in a row, labelled underneath
           (left to right): 'COST', 'RELIABILITY',
           'SATISFACTION'. No actual gauges yet. Clean 16:9
           landscape. Spell exactly."
)
```

The fields:

- `kind` — one of `infographic` or `omni_realistic`.
- `is_beat_start` — True for the first sub-shot of a beat
  (triggers fresh slide generation); False for the rest.
- `narration` — the one sentence that will be spoken aloud.
- `slide` — a design brief for the slide (used only for
  beat-start sub-shots).
- `edit_instruction` — used instead of `slide` on intra-beat
  sub-shots: tells Nano Banana Pro what one thing to change
  relative to the previous slide.

That is the entire authoring surface. From these declarative
plans the pipeline produces every API call, every audio and
video asset, and the final assembled lesson, with no manual
intervention.

### 2.5 Per-Segment Decomposition (All 11 Segments)

The following table lists every segment with its beat count and
sub-shot breakdown by kind. The first three rows following the
header should be read: *Segment 1 has 3 beats and 6 sub-shots; 1
of those sub-shots is a beat-start fade-in, 2 are realistic
cinematic clips (used as beat openers), 3 are intra-beat
Omni-animate sub-shots.*

| # | Title | Beats | Sub-shots | Fade-in | Realistic | Animate | Static |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 | Selection in everyday life | 3 | 6 | 1 | 2 | 3 | 0 |
| 2 | Goal, option, criterion | 3 | 10 | 3 | 0 | 7 | 0 |
| 3 | Need and constraints | 3 | 9 | 3 | 0 | 5 | 1 |
| 4 | Essential and desirable criteria | 4 | 8 | 2 | 2 | 4 | 0 |
| 5 | Hard and soft criteria | 3 | 8 | 3 | 0 | 5 | 0 |
| 6 | Priorities and trade-offs | 4 | 8 | 4 | 0 | 4 | 0 |
| 7 | A structured selection process | 4 | 11 | 4 | 0 | 7 | 0 |
| 8 | Life crossroads | 4 | 8 | 3 | 1 | 4 | 0 |
| 9 | Common decision mistakes | 2 | 9 | 2 | 0 | 6 | 1 |
| 10 | Post-selection metrics | 4 | 10 | 4 | 0 | 4 | 2 |
| 11 | Recap: choose, measure, improve | 2 | 10 | 2 | 0 | 8 | 0 |
| **Totals** | | **36** | **97** | **31** | **5** | **56** | **5** |

Notes:

- **Realistic sub-shots are always beat-starts.** A segment with
  a realistic opener has one of its "beat-start" slots taken by
  the realistic kind rather than a fade-in slide. Only Segments 1,
  4, and 8 use realistic beats.
- **Static-hold sub-shots are always non-beat-starts.** They
  continue the narration over a slide that is already on screen.
- **Omni-animate is the dominant kind** (56 of 97, ~58 %), which
  is why the Omni-edit line item is the largest cost driver.

---

## Section 3 — End-to-End Walkthrough: One Beat, Step by Step

This section demonstrates the pipeline by tracing a single beat
from the plan file to the finished segment clip. The example is
**Segment 10, Beat 1 ("Set expectations before choosing")** —
three sub-shots that together produce about 19 seconds of finished
video. Section 3.7 then shows how all four of Segment 10's beats
combine into a full 57-second segment.

### 3.1 The Input (what the plan file contains for this beat)

Beat 1 has three sub-shots. In plain English:

| Sub-shot | Kind | Narration | What should happen visually |
|---|---|---|---|
| 1 | beat-start | "A good selection decision doesn't end when you pick — it ends when you check." | A fresh slide appears: dashboard outline with three empty gauge slots labelled COST, RELIABILITY, SATISFACTION |
| 2 | omni-animate | "Did the choice actually deliver what we hoped for?" | Gauges fill in; target zones in soft green appear on each gauge |
| 3 | static-hold | "Set the expectations first. Before you choose, write down what 'good' would look like — cost, reliability, how satisfied you'd be." | No visual change; the previous frame holds while the sentence continues |

### 3.2 Sub-shot 1 — Beat-start (fresh slide)

- **Step A — TTS call.** The sentence is sent to Gemini TTS with
  voice="Kore". Returns a WAV file. Duration: ~5.2 seconds.
- **Step B — Pad the audio.** ffmpeg prepends 0.3 s of silence and
  appends 0.2 s of silence → padded audio duration 5.7 s.
- **Step C — Generate the fresh slide.** The `slide` text prompt is
  sent to Nano Banana Pro's generate mode. Returns a PNG at
  1280×720 (or 1920×1080 for the hi-res run): the empty dashboard
  with the three labelled slots.
- **Step D — Still image → 5.7-s video.** ffmpeg takes the PNG,
  fades up from white over 0.3 s, holds steady for 5.4 s. No Omni
  call is made for a beat-start sub-shot.
- **Step E — Mux.** ffmpeg combines the padded WAV with the 5.7-s
  video into one MP4.

**API calls used:** 1 TTS + 1 Nano Banana Pro generate. **Cost at
720 p:** ~USD 0.14.

### 3.3 Sub-shot 2 — Omni-animate (gauges appearing)

- **Step A — TTS call.** Returns a ~4.0-s WAV.
- **Step B — Pad the audio.** 0.3 + 4.0 + 0.2 = 4.5 s padded.
- **Step C — Generate the "after" slide (Nano Banana Pro edit).**
  The previous slide is sent to Nano Banana Pro in edit mode with
  the `edit_instruction` (fill in the three gauges, add green
  target markers, keep everything else the same). Returns a new
  PNG.
- **Step D — Animate the transition with Omni.** The "before" slide
  plus an animation prompt are sent to Gemini Omni in edit mode.
  Omni returns a **10-second MP4** of that transition — its
  minimum billable output.
- **Step E — Trim the Omni clip.** ffmpeg keeps only the first
  4.5 s; the remaining 5.5 s are discarded. *This is the Omni
  billed-vs-used point.*
- **Step F — Mux.** ffmpeg combines the padded WAV with the 4.5-s
  trimmed Omni video.

**API calls used:** 1 TTS + 1 Nano Banana Pro edit + 1 Omni edit.
**Cost at 720 p:** ~0.001 + ~0.135 + (10 s × USD 0.07) = USD 0.84.

### 3.4 Sub-shot 3 — Static-hold

- **Step A — TTS call.** Returns a ~8.5-s WAV.
- **Step B — Pad the audio.** 9.0 s padded.
- **Step C — Nano Banana Pro "keep exact" pass-through.** The
  previous slide is sent to Nano Banana Pro's edit mode with the
  "keep the slide exactly the same" instruction, which returns
  essentially the same image. This pass-through maintains the edit
  chain's reference frame.
- **Step D — Hold the previous frame.** No Omni call. ffmpeg
  extends the last frame of sub-shot 2 to a 9.0-s still-frame
  video.
- **Step E — Mux.**

**API calls used:** 1 TTS + 1 Nano Banana Pro (pass-through) edit.
**Cost at 720 p:** ~USD 0.14.

### 3.5 Beat 1 Totals

| Metric | Value |
|---|---:|
| Sub-shots in this beat | 3 |
| TTS calls | 3 |
| Nano Banana Pro calls | 3 (1 generate, 2 edit) |
| Omni edit calls | 1 |
| Finished video duration | 19.2 s |
| Approximate cost at 720 p | USD 1.12 |

### 3.6 How Beats Become Segments, and Segments Become the Lesson

Once all 10 sub-shots of Segment 10 are produced, ffmpeg
concatenates them end-to-end with **hard cuts** (no cross-fade).
The output is one segment MP4, approximately 57 seconds long.

Once all 11 segments are produced, ffmpeg concatenates them in
**stream-copy mode** — a mode that copies the compressed video and
audio streams between files without re-encoding. The output is the
final lesson MP4.

### 3.7 Full Segment Walkthrough — Segment 10's Four Beats

Beat 1 was traced step-by-step above. To illustrate how a full
segment composes, here are all four of Segment 10's beats in
summary form.

| Beat | Beat topic | Sub-shots | Kinds | Duration | API calls (720 p) |
|---|---|---:|---|---:|---:|
| 1 | Set expectations before choosing | 3 | fade-in + animate + static | ~19 s | 3 TTS + 3 NB Pro + 1 Omni edit |
| 2 | Then measure the result | 2 | fade-in + animate | ~11 s | 2 TTS + 2 NB Pro + 1 Omni edit |
| 3 | Expected vs actual | 3 | fade-in + static + animate | ~17 s | 3 TTS + 3 NB Pro + 1 Omni edit |
| 4 | Review and improve | 2 | fade-in + animate | ~10 s | 2 TTS + 2 NB Pro + 1 Omni edit |
| **Segment 10 totals** | | **10** | | **~57 s** | **10 TTS + 10 NB Pro + 4 Omni edit** |

Segment 10 renders in approximately 8 minutes 54 seconds of wall
clock time at 720 p and costs approximately USD 4–5. The rest of
the 11 segments compose the same way, with slightly different
mixes of kinds depending on their content.

---

## Section 4 — Alternatives Tested, Step by Step

Each step of the pipeline has a history of alternatives that were
evaluated and rejected. The current configuration is the result of
every one of those tests. This section records what was tried, what
happened, and why the current choice was made. Section 5 then looks
forward: given what is in place today, what levers remain available
for reducing cost or increasing accuracy going forward.

### 4.1 Slide Generation Model

| Option | Price per image | Tried in | Result |
|---|---:|---|---|
| Nano Banana (`gemini-3.1-flash-image`) | ~USD 0.07 | Run A, Run B | Spelling errors on labels, titles, numbers. Senior reviewer rejected the output. |
| **Nano Banana Pro (`gemini-3-pro-image`) — CHOSEN** | **~USD 0.135** | **Run C** | Clean text rendering across all 11 segments, human-verified. |
| Imagen | N/A | Config-level test earlier in project | Does not support this Vertex project at all. Dropped. |

### 4.2 Video / Animation Model

| Option | Price | Tried in | Result |
|---|---:|---|---|
| Veo 3.1 Lite | USD 0.10 / s (10-s clips) | Run A | Consumed USD 31 of the USD 35.81 total cost. Only works in `us-central1`. Rejected a specific input clip inexplicably mid-testing. |
| Veo Extend | Same | Early capability testing | Rejected clips for reasons not surfaced by the API. Unreliable. |
| Gemini Omni 1.1 Flash preview | USD 0.07 / s | Run B | Preview version scheduled for shutdown by Google. Replaced. |
| **Gemini Omni 1.2 Flash GA — CHOSEN** | **USD 0.07 / s (720 p), USD 0.15 / s (1080 p)** | **Run C** | 61 calls, zero failures. Only works in the "global" region. |

### 4.3 Animation Approach — The Main Iteration Story

| Iteration | Approach | Result |
|---|---|---|
| T0 (Run B default) | Hold the Nano Banana slide statically for the beat's duration | "Feels like slideshow, not a video." Senior rejected. |
| T1 | One Omni call per beat: give Omni the slide + full beat narration | Sync drifted. Omni's internal timing is a black box. |
| T1b | Sub-shots (one per sentence) + 0.4-s cross-fade | Cross-fade bled visual into previous sentence's audio window. |
| T1c | Hard cuts + 0.3-s lead-in + 0.2-s tail + pure Nano Banana Pro slides | Sync good. Visuals a slideshow. |
| T1c + Ken Burns | 2.5 % zoom per sub-shot | "Zoom looks weird." |
| **T1d — CHOSEN** | **Per-sub-shot Omni edit for element-level animation** | **Element-level motion, perfectly synchronized to narration.** |

### 4.4 Concatenation Approach

| Option | Tried in | Result |
|---|---|---|
| Re-encode concat | Run A (forced to use it because Veo's output timebases were inconsistent) | Works but slower; slight quality loss. |
| **Stream-copy concat — CHOSEN** | **Runs B and C** | Faster, no quality loss. |

### 4.5 Text-to-Speech

Only Gemini 2.5 Flash Preview TTS with voice "Kore" has been used.
Alternatives (Azure Neural TTS fallback, Gemini 2.5 Pro Preview
TTS, other Gemini voice presets) are available but were not
scale-tested because Kore met the quality bar on first use.
Section 5.3 lists the full alternative set.

---

## Section 5 — Cost, Accuracy, and Model Options

This section is forward-looking: what levers are available today
for reducing the per-lesson cost, improving the per-lesson quality,
or substituting different Google Vertex AI models at each step.
All numerical estimates are confident to within approximately
±20 % of the actual run; speculative or aspirational numbers are
excluded.

### 5.1 Cost Levers (per step)

Levers that can reduce the per-lesson cost below the ~₹5,083 /
~₹9,571 figures in Section 1.6, together with the quality
trade-offs and whether engineering work is required.

| Step | Lever | Est. saving per lesson | Trade-off | Status |
|---|---|---:|---|---|
| Narration (TTS) | None available — already at ~₹12/lesson. | — | — | — |
| Slide generation | Mix Nano Banana Pro (for text-heavy slides) + non-Pro Nano Banana (for icon- or layout-only slides) | ~₹300–500 (720 p & 1080 p) | Minor; requires careful plan-authoring discipline to classify each slide; risk of a "text-light" slide actually having a label that then misspells. | Not implemented |
| Slide generation | Skip the 5 "keep exactly" pass-through Nano Banana Pro calls on static-hold sub-shots by reusing the previous frame file directly | ~₹60 | None; a simple code change. | Not implemented; ~2 hours engineering |
| Animation (Omni edit) | Batch 2 adjacent short sub-shots into one 10-s Omni call and split the output post-hoc. Recovers most of the current ~280 s of billed-but-discarded Omni output. | ~₹1,400–1,750 (720 p), ~₹3,100–3,900 (1080 p) | Harder to control per-sub-shot timing; requires more careful split logic and some per-batch prompt engineering. | Not implemented; ~1 week engineering |
| Animation (Omni edit) | Route simple reveals (one element fades or slides in) to ffmpeg filter composition instead of Omni edit. Likely 20–30 of the 56 Omni-animate sub-shots qualify. | ~₹1,000–1,900 (720 p), ~₹2,100–4,200 (1080 p) | Simple reveals lose some fluidity; ffmpeg fades look slightly more mechanical than Omni's AI motion. | Not implemented; ~1 week engineering |
| Animation (Omni edit) | Drop Omni edit entirely (revert to pure Nano Banana Pro slides with ffmpeg fade-ins) | ~₹3,600 (720 p), ~₹7,700 (1080 p) | Senior reviewer rejected this approach in iteration T1c as "slideshow, not a video." | **Not advised.** Available as a last-resort cost floor. |
| Realistic clips (Omni text-to-video) | Skip realistic beats entirely (make all beats infographic) | ~₹320 (720 p), ~₹690 (1080 p) | Loses the two cinematic openers (Segment 1, Segment 8); opener feel becomes less varied. | Available; a plan-authoring decision per lesson. |
| Resolution | Produce only 720 p; skip the 1080 p pass | ~₹4,500 per lesson | 1080 p output unavailable; standard-resolution only. | User decision; already a configuration choice. |
| Assembly (ffmpeg) | None — already zero per-use cost. | — | — | — |

**Approximate aggregate.** Combining the three Omni-related
engineering levers (batching + ffmpeg composition for simple
reveals + skipping static-hold pass-throughs), per-lesson cost could
realistically be driven from **~₹5,083 to ~₹2,700–3,200 at 720 p**
and from **~₹9,571 to ~₹4,500–5,500 at 1080 p**. This would
require approximately two weeks of engineering effort and some
regression testing.

### 5.2 Accuracy Levers (per step)

Levers that can raise the per-lesson quality above today's output,
together with the cost delta for each.

| Step | Lever | Cost delta per lesson | Quality improvement | Status |
|---|---|---:|---|---|
| Narration (TTS) | Switch to `gemini-2.5-pro-preview-tts` for the narrator voice | ~₹20 extra | Marginally smoother prosody; indistinguishable to most listeners. | Not scale-tested |
| Narration (TTS) | Switch voice preset (Puck, Charon, Fenrir, Aoede, Zephyr, Leda, Orus) | ₹0 (same model) | Different tonal character — male voices, more energetic deliveries, etc. Preset choice is a style decision, not a quality decision. | Available |
| Slide generation | Already at ceiling for text-bearing slides with Nano Banana Pro. | — | — | — |
| Slide generation | Multi-pass review: generate slide, programmatically verify text with OCR, regenerate if any defect | ~₹50–200 extra per lesson (depends on regeneration rate) | Guarantees zero spelling defects even on edge cases. | Not implemented |
| Animation (Omni edit) | Longer Omni output per sub-shot (use closer to the full 10-s clip) | No extra cost (already billed for 10 s) | Smoother animation tails; small quality lift. | Available as a prompt-engineering change |
| Animation (Omni edit) | Switch realistic beats from Omni text-to-video to Veo 3.1 Lite | ~₹140 extra per realistic clip = ~₹700 per lesson for 5 clips | More cinematic realism, filmic lighting. Region-limited (us-central1 only). | Available but not recommended given cost and region constraints |
| Realistic clips | Use Veo 3.1 Lite instead of Omni text-to-video | ~₹140 extra per clip | More cinematic realism. | Same as above |
| Resolution | Render at 1080 p instead of 720 p | ~₹4,500 extra | Visibly sharper on large screens; same clarity on phones. | Already delivered both |
| Review loop | Add a human review pass per lesson with targeted segment regeneration | ~₹100–400 extra per lesson (depends on regeneration rate) | Catches any rare model-side glitches not visible to automated checks. | Standard practice; already applied to the delivered lesson |

### 5.3 Model Options (per step, all Google / Vertex AI)

Each table below lists the Google Vertex AI models available for
that step. The "verified on this project" column indicates whether
the model has been proven to work against the project's Vertex
tenancy in actual testing — not a documentation claim.

**Narration (TTS)**

| Model | Rate | Verified on project? | Where used |
|---|---|---|---|
| `gemini-2.5-flash-preview-tts` (voice: Kore) | USD 10 / 1M audio-out tokens | Yes — all runs | **Current, delivered lesson** |
| `gemini-2.5-pro-preview-tts` | Higher tier, rate not yet published | Available in config, not scale-tested | Available |
| Voice presets (Puck, Charon, Fenrir, Aoede, Zephyr, Leda, Orus) | Same rate as current model | Only Kore live-verified at scale | Available |
| Azure Neural TTS (fallback vendor, en-US-JennyNeural) | Azure pricing | Available as configured fallback, not used in this lesson | Fallback |

**Slide generation**

| Model | Rate | Verified on project? | Where used |
|---|---|---|---|
| `gemini-3-pro-image` (Nano Banana Pro) | USD 120 / 1M image-out tokens | Yes — Run C | **Current, delivered lesson** |
| `gemini-3.1-flash-image` (Nano Banana) | USD 60 / 1M image-out tokens | Yes — Runs A & B | Available (produces spelling errors; use only for image-only / text-free slides) |
| Imagen | N/A | Does not support this Vertex project | Dropped |

**Animation / Video**

| Model | Rate | Verified on project? | Where used |
|---|---|---|---|
| `gemini-omni-1.2-flash` (edit + text-to-video) | USD 0.07 / s at 720 p, USD 0.15 / s at 1080 p | Yes — Run C | **Current, delivered lesson** |
| `gemini-omni-1.1-flash-preview` | USD 0.07 / s | Yes — Run B | Rollback only; scheduled for shutdown by Google |
| Veo 3.1 Lite | USD 0.10 / s (10-s clips) | Yes — Run A | Available for realistic beats only; region-limited to us-central1 |
| Veo Extend | Same as Veo 3.1 | Yes — early capability testing | Unreliable; not recommended |

**Assembly**

| Tool | Rate | Notes |
|---|---|---|
| ffmpeg (local) | Free | The only option used; no AI alternative is required or beneficial for the assembly step. |

### 5.4 Authoring: Current Manual Process and the Automation Option

**Important — currently excluded from the pipeline cost figures.**
The segment plans that drive the pipeline are presently authored
**by a human**. A domain expert writes each plan file (titles,
beats, narration sentences, slide design briefs). This typically
takes approximately one engineer-day per lesson for a first draft
that would pass review without regeneration, plus review and
revision passes.

The per-lesson figures in Section 1.6 (~₹5,083 at 720 p,
~₹9,571 at 1080 p) are compute-only; they do **not** include the
human authoring day, which at TCS iON cost rates is typically a
larger line item than the entire compute total.

**Automating authoring is a planned follow-on deliverable.** The
intended design is a utility that takes a topic plus a target
duration and emits a complete segment-plan draft that the
existing rendering pipeline then produces. This step, once built,
will itself call a large-language model (most likely
`gemini-2.5-pro` or similar) to generate the plan. Rough
cost estimate for the LLM-based authoring call:

| Assumption | Value |
|---|---:|
| Input tokens per segment plan (topic + style guide) | ~2,000 |
| Output tokens per segment plan (full structured plan) | ~3,000 |
| Segments per lesson | 11 |
| Model | `gemini-2.5-pro` or equivalent |
| Representative rate (input) | USD 1.25 / 1M input tokens |
| Representative rate (output) | USD 10 / 1M output tokens |
| **Estimated authoring API cost per lesson** | **~USD 0.36 / ~₹33** |

In addition to this direct API cost, authoring automation would
add:

- **Prompt-engineering maintenance** — an ongoing engineering
  effort, not a per-lesson cost.
- **Review iterations** — an LLM-generated plan may require one
  or two regeneration passes per lesson; call it ~USD 1 / ~₹92
  per lesson of extra API cost at the upper end.

**Net effect.** Automating authoring reduces the per-lesson human
effort from approximately one engineer-day to approximately one
engineer-hour (for review and tweaks), while adding approximately
**₹30–150 per lesson of additional API cost**. The human-time
saving dominates the compute addition by two orders of magnitude.

---

## Section 6 — System Architecture and Implementation

### 6.1 Pipeline Overview

The lesson is produced by a Python pipeline
(`scripts/full_lesson/t1d_full_lesson.py`) orchestrated over a
shared capability layer (`iav/capabilities/`) that mediates every
call to Vertex AI.

```
Segment plans (11 Python files)
    |
    v
For each segment:
    plan  -->  list of sub-shots
        |
        v
    For each sub-shot:
        narration script  -->  Gemini TTS       -->  audio file
        slide instruction -->  Nano Banana Pro  -->  slide image
        (if animated)  slide image + prompt  -->  Omni edit        -->  clip
        (if realistic) text prompt           -->  Omni text-to-video --> clip
        (if static hold) previous frame held to audio duration
        |
        v
    Concatenate sub-shot clips  -->  segment MP4
    |
    v
Concatenate 11 segment MP4s  -->  final lesson MP4
```

### 6.2 Narration-First Timing Model

The sub-shot is the unit of timing synchronization. For each
sub-shot:

1. The narration sentence is sent to Gemini TTS, which returns a
   WAV audio clip. Let its duration be N seconds.
2. A leading silence of 0.3 seconds and a trailing silence of
   0.2 seconds are added, producing a padded audio duration of
   N + 0.5 seconds.
3. The visual component (slide or animated clip) is trimmed or
   held to match N + 0.5 seconds exactly.

### 6.3 Slide Generation

- **Fresh generation (beat-start).** The first infographic of a
  beat is generated from a detailed prompt describing the complete
  slide: title, layout, colors, textual elements with exact
  spelling. Presented with a soft fade-in from white.
- **Edited chain (intra-beat).** Subsequent slide states within
  the same beat are produced by calling the image model in edit
  mode on the previous slide state.

### 6.4 Animation Generation

Element-level motion is produced by Gemini Omni 1.2 Flash in edit
mode. The previous slide state is submitted with an animation
instruction; Omni returns a 10-second clip, trimmed to the
sub-shot's padded audio duration.

Realistic beats are produced in text-to-video mode: a text prompt
without a reference image, returning a fixed 10-second clip.

### 6.5 Static Holds

The previous frame is held for the sub-shot's padded audio
duration. No call to Gemini Omni is made; a short pass-through
call to Nano Banana Pro with a "keep exactly as is" instruction
maintains the slide chain's reference frame for any subsequent
intra-beat edit.

### 6.6 Assembly and Verification

Each segment's sub-shots are concatenated with hard cuts using
ffmpeg. The 11 segment MP4s are then concatenated in stream-copy
mode. A post-concatenation duration check compares the probed
duration of the final file to the sum of its inputs' probed
durations and raises an error if the two differ beyond a configured
tolerance.

### 6.7 Per-Segment Measurements

| Segment | Final Duration | 720p Wall-Clock | 720p Size | 1080p Wall-Clock | 1080p Size |
|---|---:|---:|---:|---:|---:|
| 1 | 37.6 s | 6 min 01 s | 5.87 MB | 6 min 15 s | 10.96 MB |
| 2 | 42.5 s | 10 min 15 s | 1.87 MB | 11 min 12 s | 3.38 MB |
| 3 | 46.7 s | 8 min 31 s | 1.73 MB | 8 min 57 s | 2.48 MB |
| 4 | 66.1 s | 8 min 05 s | 6.01 MB | 9 min 03 s | 12.67 MB |
| 5 | 55.8 s | 7 min 25 s | 1.91 MB | 9 min 11 s | 3.54 MB |
| 6 | 45.1 s | 7 min 18 s | 1.86 MB | 7 min 51 s | 3.04 MB |
| 7 | 55.5 s | 10 min 56 s | 2.19 MB | 12 min 07 s | 3.73 MB |
| 8 | 50.3 s | 7 min 08 s | 4.58 MB | 7 min 49 s | 7.71 MB |
| 9 | 55.1 s | 9 min 12 s | 2.16 MB | 10 min 09 s | 3.25 MB |
| 10 | 57.1 s | 8 min 54 s | 2.33 MB | 9 min 58 s | 4.20 MB |
| 11 | 38.3 s | 10 min 37 s | 1.51 MB | 12 min 01 s | 2.37 MB |
| **Final concatenated lesson** | **9 min 10 s** | **94 min 25 s** | **30.5 MB** | **104 min 39 s** | **54.7 MB** |

The final file-size figures above are smaller than the arithmetic
sum of the segment file sizes (32.0 MB at 720 p and 57.3 MB at
1080 p). ffmpeg's stream-copy concatenation removes duplicated MP4
container headers.

### 6.8 Operational Commands

```
pip install -r requirements.txt

# Standard resolution:
python scripts/full_lesson/t1d_full_lesson.py --resolution 720p

# High resolution:
python scripts/full_lesson/t1d_full_lesson.py --resolution 1080p
```

---

## Section 7 — How Billing Works

### 7.1 Tokens

Three of the four models (Nano Banana Pro, TTS, and all
text-based Gemini models) are billed by **tokens**. For text, one
token is roughly three-quarters of a word. For images, pixels are
converted to a token count internally. For audio, there are
approximately 25 audio tokens per second of speech.

- **Nano Banana Pro images:** USD 120 per million output tokens.
  Each image ≈ 1,120 tokens, so one image costs about USD 0.135.
- **Gemini TTS:** USD 10 per million audio output tokens. A
  typical five-second sentence ≈ 130 audio tokens ≈ USD 0.0013.

### 7.2 Video Seconds (Omni) and the Billed-vs-Used Point

Gemini Omni is priced per second of video output. Every clip is
exactly 10 seconds, so every call is billed as 10 seconds.

- **720 p:** USD 0.07 per second → USD 0.70 per call.
- **1080 p:** USD 0.15 per second → USD 1.50 per call.

**The billed-vs-used problem.** The pipeline trims each Omni edit
clip to the padded audio duration (3–8 s). Google still charges for
the full 10 seconds. Across 56 Omni edit calls, approximately 280
seconds of generated video is discarded — about USD 19 at 720 p /
USD 42 at 1080 p of billed output that does not appear in the
finished file. Section 5.1 describes the engineering path to
recover most of this.

### 7.3 Why 1080 p Costs Approximately Twice 720 p

Three of the four cost lines are unchanged by resolution:

- Nano Banana Pro slides: token count roughly the same.
- Gemini TTS: audio has no resolution.
- ffmpeg: no API cost.

Only Omni's rate changes with resolution. Because Omni is ~75 % of
the 720 p total, doubling it approximately doubles the total.

### 7.4 ffmpeg Costs Nothing Per Use

Local processing runs on the project's own server using ffmpeg,
which is free and open-source.

### 7.5 Total API Calls Per Lesson

| Model | Call count per lesson |
|---|---:|
| Gemini TTS | 97 |
| Nano Banana Pro | 92 |
| Gemini Omni (edit mode) | 56 |
| Gemini Omni (text-to-video mode) | 5 |
| **Total** | **250** |

Every call is logged with its timestamp, model name, request mode,
and response size.

---

## Section 8 — Reference

### 8.1 Glossary of Terms

- **Beat.** A conceptual sub-topic within a segment, typically
  2 to 4 sentences long. 36 beats in the delivered lesson.
- **Beat-start sub-shot.** The first sub-shot of a beat. Produces
  a fresh slide via Nano Banana Pro generate mode, presented with
  a fade-in from white.
- **Codec.** The compression format used to encode video or audio.
  The delivered lesson uses H.264 for video and AAC for audio.
- **Edit chain.** The sequence of slide states within a beat, each
  produced by calling Nano Banana Pro in edit mode on the previous
  slide.
- **ffmpeg.** A free command-line tool used throughout the
  pipeline for all local audio and video manipulation. Not AI.
- **Gemini Omni (`gemini-omni-1.2-flash`).** The video-generation
  model used for all animated and realistic clips.
- **Lesson.** The complete delivered MP4 file, 9 minutes 10 seconds
  long.
- **LEAD_IN / TAIL.** The 0.3-second and 0.2-second silence
  padding added to the beginning and end of each sub-shot's
  audio, respectively.
- **Nano Banana Pro (`gemini-3-pro-image`).** The image-generation
  model used for all infographic slides.
- **Omni-animate sub-shot.** An intra-beat sub-shot that
  introduces a new visual element.
- **Omni-realistic sub-shot.** A sub-shot that renders a cinematic
  realistic clip instead of an infographic.
- **Pipeline.** The Python orchestration script
  (`scripts/full_lesson/t1d_full_lesson.py`) that reads the
  segment plans and produces the finished lesson.
- **Plan file.** A Python file (`scripts/full_lesson/t1d_plans/
  segNN.py`) that declares one segment's title and sub-shots.
- **Segment.** One of the 11 top-level divisions of the lesson,
  each covering one topic.
- **Static-hold sub-shot.** An intra-beat sub-shot that extends
  the narration over the previous frame without any visual
  change.
- **Stream-copy.** An ffmpeg concatenation mode that copies the
  compressed video and audio streams between files without
  re-encoding.
- **Sub-shot.** The atomic unit of the pipeline: one sentence of
  narration paired with one visual state. 97 sub-shots in the
  delivered lesson.
- **Timebase.** The internal time-stamping scale used by an MP4
  file's video stream.
- **TTS (`gemini-2.5-flash-preview-tts`).** The text-to-speech
  model used for all narration.
- **Vertex AI.** Google Cloud's platform for running Google's own
  AI models.

### 8.2 Related Documents

- `docs/VIDEO_CAPABILITIES.md` — reference for each video
  capability in the proof-of-concept.
- `docs/SELECTION_CRITERION_PIPELINE_DEEP_DIVE.md` — engineering
  reference for the full iteration history of the lesson pipeline.
- `docs/RUN_C_OBSERVATIONS.md` — engineering observations log for
  the delivered run.

---

*End of report.*
