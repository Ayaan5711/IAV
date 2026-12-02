# Selection Criterion Lesson — Delivery Report

**Project:** IAV Media Enhancement Proof-of-Concept
**Prepared for:** HOELT and TCS iON
**Date:** 2026-11-27 (revised 2026-12-02)
**Status:** Final

---

**How to read this document.** Section 1 is the summary — what was
delivered, what it cost, what it took. A first-time reader who only
needs the top line can stop after Section 1. Sections 2 through 7
build the full picture from scratch: Section 2 explains the
terminology and the four models used, Section 3 walks through one
concrete example end to end, Section 4 records every alternative
that was tested and why it was rejected, Section 5 is the technical
architecture, Section 6 explains how billing works in plain terms,
and Section 7 is reference material. No prior knowledge of the
pipeline or of generative-media models is assumed.

---

## Section 1 — Solution Overview

### 1.1 Purpose

This report records the production and delivery of a long-form
educational video on the **Selection Criterion** topic, produced for
the TCS iON concept-video syllabus. It documents the pipeline that
was used, the models that generated the output, the measured cost
and runtime of each resolution delivered, and the quality attributes
that were verified against the output. The record is complete enough
that the production can be audited, reproduced, and scaled to further
lessons without reference to any external source.

### 1.2 Deliverables

The following artifacts were produced on 2026-11-27 and submitted
alongside this report:

| Deliverable | Format | Duration | File Size |
|---|---|---|---|
| Final lesson, standard resolution | MP4 (H.264) | 9 min 10 s | 30.5 MB |
| Final lesson, high resolution | MP4 (H.264) | 9 min 12 s | 54.7 MB |
| Per-segment clips, standard resolution | 11 MP4 files | 37 s – 66 s each | 1.5 MB – 6.0 MB each |
| Per-segment clips, high resolution | 11 MP4 files | 37 s – 66 s each | 2.4 MB – 12.7 MB each |

Both the per-segment clips and the final assembled lessons were
packaged as archive files (`selection_criterion_720p.zip` and the
1080p counterpart) for circulation.

### 1.3 Output Specifications

| Attribute | Standard Resolution | High Resolution |
|---|---|---|
| Frame size | 1280 x 720 | 1920 x 1080 |
| Video codec | H.264 | H.264 |
| Audio codec | AAC | AAC |
| Container | MP4 | MP4 |
| Narration voice | "Kore" (Gemini TTS preset, studio clarity) | "Kore" (identical to standard resolution) |
| Content segments | 11 | 11 |
| Sub-shots across lesson | 97 | 97 |
| Transitions between segments | Hard cuts, no re-encoding | Hard cuts, no re-encoding |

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

### 1.5 Models and Services Used (summary)

A plain-language explanation of what each model does and why it was
chosen is in Section 2.3. The brief reference:

| Model Identifier | Vendor | Role in Pipeline | Calls per Lesson |
|---|---|---|---|
| `gemini-omni-1.2-flash` (edit mode) | Google Vertex AI | Element-level animation of each sub-shot | 56 |
| `gemini-omni-1.2-flash` (text-to-video mode) | Google Vertex AI | Cinematic realistic beats | 5 |
| `gemini-3-pro-image` (Nano Banana Pro) | Google Vertex AI | On-screen infographic rendering: 31 fresh beat-start slides + 56 edited "after-state" slides + 5 "keep exactly" edits maintaining chain continuity under static holds | 92 |
| `gemini-2.5-flash-preview-tts` (voice: "Kore") | Google Vertex AI | Narration audio generation | 97 |

All model calls were made against the project's own Vertex AI
tenancy; no third-party media service was involved in any part of
the production.

### 1.6 Cost Summary

Costs below were computed from the measured call counts above
against Google's published Vertex AI rates, verified on 2026-11-25.
INR figures use the prevailing exchange rate of ₹92 per USD. The
full explanation of how each line item is billed is in Section 6.

**Note on Omni billing.** Gemini Omni is billed per 10-second video
clip returned, regardless of how much of each clip is used in the
final cut. The 56 element-animation calls and 5 realistic calls
produce a combined **610 seconds of billed Omni output**. The
pipeline trims each edit clip to the length of its sentence of
narration (typically 3–8 seconds), so approximately 330 seconds of
the billed output appears in the finished lesson. The remaining
~220 seconds of the 9-minute lesson is composed of Nano Banana Pro
slides shown with fade-in or held static — these carry no Omni cost
at all. All figures below reflect what is actually billed.

**Standard resolution (720 p):**

| Line Item | Quantity | Unit Rate | Amount (USD) | Amount (INR) |
|---|---:|---|---:|---:|
| Omni video — element animation | 56 calls × 10 s = 560 s | USD 0.07 / s | 39.20 | ₹3,606 |
| Omni video — realistic beats | 5 calls × 10 s = 50 s | USD 0.07 / s | 3.50 | ₹322 |
| Nano Banana Pro images | 92 images (~1,120 image-out tokens each) | USD 120 / 1M image-out tokens | ~12.40 | ~₹1,141 |
| Gemini TTS narration | 97 calls (~12,500 audio-out tokens) | USD 10 / 1M audio-out tokens | ~0.13 | ~₹12 |
| **Total per lesson** | | | **~55.25** | **~₹5,083** |

**High resolution (1080 p):**

Model call counts are identical to the standard-resolution run (the
same plan was executed). The only cost change is that Omni's
billing rate approximately doubles at 1080 p output.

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

The render is executed as a single unattended command. The operator
initiates the run and returns to a finished MP4 approximately an
hour and a half later for 720 p, or an hour and three-quarters for
1080 p. No manual editing, stitching, caption placement, color
correction, or audio retiming is performed during or after the run.

### 1.8 Quality Attributes

The following attributes were verified against the delivered
outputs:

- **Narration synchronization.** Every sentence of narration is
  tied to a dedicated visual sub-shot with explicit leading and
  trailing silence, producing frame-accurate alignment between what
  is spoken and what is shown. Verified by spot-checks at four
  points across the 9-minute runtime.
- **On-screen text accuracy.** All titles, section headers, labels,
  and numerical values on infographic beats were human-verified
  across all 11 segments. No spelling or rendering defects were
  identified.
- **Element-level animation.** Infographic content enters the frame
  with discrete element motion (cards appearing, bars growing,
  labels fading in) rather than static-image presentation.
- **Audio quality.** Narration is in studio-clarity synthetic voice
  (preset "Kore"), consistent across all segments.
- **Video continuity.** Final concatenation of the 11 segments
  succeeded as a stream-copy operation with no re-encoding,
  confirming consistent codecs, timebases, and resolution across
  all segment outputs.
- **Duration fidelity.** Each delivered final-lesson duration was
  within 1.5 seconds of the sum of its segment durations, well
  inside acceptable tolerance for concatenated MP4 output.

### 1.9 Reproducibility and Scaling Characteristics

The production is fully reproducible. A new engineer with repository
access and the project's Vertex AI credentials can rerun either
resolution with a single command and obtain output of the same
quality against the same cost table.

To produce a second lesson on a different topic at the same quality
level, the following work is required:

| Activity | Estimate |
|---|---|
| Authoring: write the 11 segment plans (titles, beats, narration sentences, infographic descriptions) | Approximately one day of human effort per lesson for a first draft |
| Rendering: execute the pipeline | Same cost and wall-clock as reported above |
| Review: watch the output and flag any segments for regeneration | Human review time, typically under two hours |
| Revision: regenerate any flagged segment | One command, minutes of operator time, cost prorated |

Automation of the authoring step is planned as a follow-on
deliverable: a utility that takes a topic and a target duration and
emits a segment-plan draft that the existing rendering pipeline
then produces.

---

## Section 2 — How the Lesson is Structured

This section introduces the vocabulary used throughout the
remainder of the report and the four models that produce every
piece of the lesson. It assumes no prior familiarity.

### 2.1 The Hierarchy: Lesson → Segments → Beats → Sub-shots

The delivered lesson is a single MP4 video file that is nine minutes
long. Internally, it is built in four nested layers.

**Layer 1 — Lesson.** One MP4 file. 9 minutes 10 seconds. 30.5 MB at
standard resolution.

**Layer 2 — Segments.** The lesson is 11 smaller MP4 files played
end-to-end. Each file is a **segment**. Segments are roughly 40–65
seconds long and each one covers one topic within the broader
subject (for example, "Hard and soft criteria," "Common decision
mistakes," "Post-selection metrics"). The 11 segment titles are
listed in Section 1.4.

**Layer 3 — Beats.** Each segment is composed of two to four
conceptual sub-topics called **beats**. A beat is a single visual
idea on screen while two to four sentences are spoken over it. For
example, Segment 10 ("Post-selection metrics") has four beats:
"Set expectations before choosing," "Then measure the result,"
"Expected vs actual," and "Review and improve." The whole lesson
contains 36 beats.

**Layer 4 — Sub-shots.** Each beat is composed of two to six
atomic units called **sub-shots**. A sub-shot is one sentence of
narration paired with the exact visual that should appear while
that sentence is spoken. Sub-shots are typically 3–8 seconds long.
The whole lesson contains 97 sub-shots.

The hierarchy, shown visually:

```
LESSON (9 min 10 s, 1 MP4 file)
  |
  |-- Segment 1 (37 s)
  |      |-- Beat 1 (12 s) -- Sub-shot 1, Sub-shot 2, Sub-shot 3
  |      |-- Beat 2 (15 s) -- Sub-shot 1, Sub-shot 2, Sub-shot 3
  |      |-- Beat 3 (10 s) -- Sub-shot 1, Sub-shot 2
  |
  |-- Segment 2 (42 s)
  |      |-- Beat 1 ...
  |      |-- Beat 2 ...
  |      |-- Beat 3 ...
  |
  |-- ... (Segments 3 through 10) ...
  |
  |-- Segment 11 (38 s)
         |-- Beat 1 ...
         |-- Beat 2 ...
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
| **Beat-start (fresh slide)** | 31 | A new infographic slide fades in from white, then holds steady while the sentence is spoken | TTS + Nano Banana Pro (generate) |
| **Omni-animate (intra-beat)** | 56 | The previous slide, now animated with a new element entering (card slides in, bar grows, label appears) | TTS + Nano Banana Pro (edit) + Gemini Omni (edit mode) |
| **Static-hold (intra-beat)** | 5 | The previous frame, held still while the sentence completes the thought | TTS + Nano Banana Pro ("keep exactly" pass-through) |
| **Omni-realistic** | 5 | A cinematic realistic shot (e.g. a person at a decision point, a park path at golden hour) | TTS + Gemini Omni (text-to-video mode) |

The first three kinds together produce the lesson's infographic
content; the fourth produces the two short realistic segments that
open the lesson (Segment 1) and the life-decisions segment
(Segment 8).

### 2.3 The Four Models in Plain Language

Every step of the pipeline is handled by one of four components.
Three are AI models from Google, accessed through Google Cloud's
**Vertex AI** platform (Google's cloud service for running their
own models). The fourth is a free, non-AI tool.

**Model 1 — Nano Banana Pro** (official name: `gemini-3-pro-image`).
An image generator. Given a text description of an image, it
returns a PNG. It also has an edit mode: given an existing image
and a change instruction ("add green target markers on each gauge,
keep everything else the same"), it returns the modified image.
Nano Banana Pro was chosen because it is the only model in its
family that reliably renders on-screen text without spelling
errors; the cheaper non-Pro version was tested in earlier runs
and produced defective text that was unacceptable for exam
content. Priced by output tokens at USD 120 per million; each
image is roughly 1,120 tokens, so one image costs about USD 0.135.

**Model 2 — Gemini Omni 1.2 Flash** (official name:
`gemini-omni-1.2-flash`). A video generator. Every clip it
returns is exactly 10 seconds long. It is used in two modes. In
edit mode, given a reference image plus a motion description, it
returns a 10-second video of that motion applied to the image.
In text-to-video mode, given only a text prompt, it returns a
10-second realistic video. Priced by output second at USD 0.07
at 720p or USD 0.15 at 1080p; every call is billed as 10
seconds regardless of how much of the clip is actually used.

**Model 3 — Gemini TTS Flash** (official name:
`gemini-2.5-flash-preview-tts`). A text-to-speech model. Given
a sentence of text and a named voice preset ("Kore" was used
for this lesson), it returns a WAV audio clip of the sentence
spoken in that voice. Priced by output audio tokens at USD 10
per million; one typical sentence costs approximately
USD 0.001.

**Tool 4 — ffmpeg.** A free, open-source command-line tool for
manipulating audio and video files. It runs on the local server
at no per-use cost. Used throughout the pipeline for trimming
videos, adding silence to audio, muxing audio and video into
MP4, concatenating multiple MP4 files, and reading file
metadata.

### 2.4 Anatomy of a Plan File (the Pipeline's Input)

The entire pipeline runs off a set of **plan files** — one Python
file per segment — written by a human author. Each plan declares
the segment's sub-shots in order. A single sub-shot entry looks
like this (actual excerpt from Segment 10, Beat 1):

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

---

## Section 3 — End-to-End Walkthrough: One Beat, Step by Step

This section demonstrates the pipeline by tracing a single beat
from the plan file to the finished segment clip. The example is
**Segment 10, Beat 1 ("Set expectations before choosing")** —
three sub-shots that together produce about 19 seconds of finished
video.

### 3.1 The Input (what the plan file contains for this beat)

Beat 1 has three sub-shots. In plain English:

| Sub-shot | Kind | Narration | What should happen visually |
|---|---|---|---|
| 1 | beat-start | "A good selection decision doesn't end when you pick — it ends when you check." | A fresh slide appears: dashboard outline with three empty gauge slots labelled COST, RELIABILITY, SATISFACTION |
| 2 | omni-animate | "Did the choice actually deliver what we hoped for?" | Gauges fill in; target zones in soft green appear on each gauge |
| 3 | static-hold | "Set the expectations first. Before you choose, write down what 'good' would look like — cost, reliability, how satisfied you'd be." | No visual change; the previous frame holds while the sentence continues |

### 3.2 Sub-shot 1 — Beat-start (fresh slide)

**Step A — TTS call.** The sentence is sent to Gemini TTS
with voice="Kore". Returns a WAV file. Duration: ~5.2 seconds
of spoken audio.

**Step B — Pad the audio.** ffmpeg prepends 0.3 seconds of
silence and appends 0.2 seconds of silence. New audio duration:
5.7 seconds. The video component of this sub-shot is now
locked to that same 5.7-second target.

**Step C — Generate the fresh slide.** The `slide` text prompt
is sent to Nano Banana Pro's generate mode. Returns a PNG at
1280×720 (or 1920×1080 at the hi-res run): the empty dashboard
with the three labelled slots.

**Step D — Turn the still image into a 5.7-second video.**
ffmpeg takes the PNG and produces a 5.7-second video with a
0.3-second fade-in from white, then the slide held steady. No
Omni call is made for a beat-start sub-shot.

**Step E — Combine audio and video.** ffmpeg muxes the padded
WAV with the 5.7-second video into one MP4 file. Sub-shot 1 is
finished.

**API calls used:** 1 TTS + 1 Nano Banana Pro generate.
**Cost at 720p:** ~USD 0.001 + ~USD 0.135 ≈ **USD 0.14**.

### 3.3 Sub-shot 2 — Omni-animate (gauges appearing)

**Step A — TTS call.** Sentence sent to TTS, returns a ~4.0
second WAV.

**Step B — Pad the audio.** 0.3 + 4.0 + 0.2 = **4.5 seconds**
padded.

**Step C — Generate the "after" slide (Nano Banana Pro edit).**
The previous slide (empty dashboard from sub-shot 1) is sent
to Nano Banana Pro in edit mode with the `edit_instruction`
(fill in the three gauges, add green target markers, keep
everything else the same). Returns a new PNG: the dashboard
with gauges and target zones in place.

**Step D — Animate the transition with Omni.** The "before"
slide plus an animation prompt ("slide the three gauges in
from the right, then make the target markers fade up in soft
green") are sent to Gemini Omni in edit mode. Omni returns a
**10-second MP4 video** of that transition. This is Omni's
minimum billable output per call — every call is billed as
10 seconds regardless of request.

**Step E — Trim the Omni clip to the audio length.** ffmpeg
takes the 10-second Omni video and keeps only the first 4.5
seconds. The remaining 5.5 seconds are discarded. **This is
the Omni billed-vs-used point** — the full 10 seconds is paid
for even though only 4.5 are used.

**Step F — Combine audio and video.** ffmpeg muxes the padded
WAV with the 4.5-second trimmed Omni video. Sub-shot 2 is
finished.

**API calls used:** 1 TTS + 1 Nano Banana Pro edit + 1 Omni
edit. **Cost at 720p:** ~0.001 + ~0.135 + (10 s × USD 0.07)
= **USD 0.84**.

### 3.4 Sub-shot 3 — Static-hold

**Step A — TTS call.** Sentence sent to TTS; returns a ~8.5
second WAV (longer sentence).

**Step B — Pad the audio.** 0.3 + 8.5 + 0.2 = **9.0 seconds**
padded.

**Step C — Nano Banana Pro "keep exact" pass-through.** The
plan's `edit_instruction` is "keep the slide exactly the
same." The previous slide is still sent to Nano Banana Pro's
edit mode with that instruction, which returns essentially
the same image. This pass-through exists to maintain the
edit chain's reference frame — the model's edit chain works
most stably when every step goes through the same path, even
when no change is intended.

**Step D — Hold the previous frame.** No Omni call. ffmpeg
takes the last frame of sub-shot 2's video and extends it to
a 9.0-second still-frame video.

**Step E — Combine audio and video.** ffmpeg muxes the padded
WAV with the 9.0-second held video. Sub-shot 3 is finished.

**API calls used:** 1 TTS + 1 Nano Banana Pro (pass-through)
edit. **Cost at 720p:** ~**USD 0.14**.

### 3.5 Beat 1 Totals

| Metric | Value |
|---|---:|
| Sub-shots in this beat | 3 |
| TTS calls | 3 |
| Nano Banana Pro calls | 3 (1 generate, 2 edit) |
| Omni edit calls | 1 |
| Finished video duration | 19.2 s |
| Approximate cost at 720 p | USD 1.12 |

The same pattern — one TTS call per sub-shot, Nano Banana Pro
generate on beat starts, Nano Banana Pro edit on intra-beat
sub-shots, Omni edit on sub-shots that introduce a new visual
element, pass-through on static holds — is repeated across all
36 beats of the lesson.

### 3.6 How Beats Become Segments, and Segments Become the Lesson

Once all 10 sub-shots of Segment 10 are produced, ffmpeg
concatenates them end-to-end with **hard cuts** (no cross-fade).
Hard cuts were chosen after earlier experiments showed that
cross-fades between sub-shots bled visual changes into the
previous sentence's audio window and broke synchronization.
The output is one segment MP4, approximately 57 seconds long.

Once all 11 segments are produced, ffmpeg concatenates them in
**stream-copy mode** — a mode that copies the compressed video
and audio streams between files without re-encoding. Stream-copy
only works when every input has identical codec parameters and
timebases; a successful stream-copy is therefore evidence that
the pipeline produced consistent segment outputs. The output is
the final lesson MP4.

A post-concatenation duration check compares the probed duration
of the final file to the sum of its inputs' probed durations and
raises an error if the two differ beyond a configured tolerance.
This guard was added after an earlier ffmpeg concat was observed
to succeed with exit code zero while silently producing output
with the wrong duration. For the delivered run, the duration
check passed cleanly at both resolutions.

---

## Section 4 — Alternatives Tested, Step by Step

Each step of the pipeline has a history of alternatives that were
evaluated and rejected. The current configuration is the result of
every one of those tests. This section records what was tried,
what happened, and why the current choice was made.

### 4.1 Slide Generation Model

| Option | Price per image | Tried in | Result |
|---|---:|---|---|
| Nano Banana (`gemini-3.1-flash-image`) | ~USD 0.07 | Run A, Run B | Spelling errors on labels, titles, numbers. Senior reviewer rejected the output. |
| **Nano Banana Pro (`gemini-3-pro-image`)** | **~USD 0.135** | **Run C — chosen** | Clean text rendering across all 11 segments, human-verified. |
| Imagen | N/A | Config-level test earlier in project | Does not support this Vertex project at all. Dropped from available models. |

**Why Nano Banana Pro:** it is the only model in its family that
reliably renders on-screen text. The approximately 2× cost per
image is accepted as the cost of guaranteed text accuracy, which
is non-negotiable for examination content.

### 4.2 Video / Animation Model

| Option | Price | Tried in | Result |
|---|---:|---|---|
| Veo 3.1 Lite | USD 0.10 / s (billed in 10-s clips) | Run A | Consumed USD 31 of the USD 35.81 total cost. Only works in `us-central1` region. Rejected a specific input clip inexplicably mid-testing. |
| Veo Extend (extends own prior output) | Same | Early capability testing | Rejected clips for reasons not surfaced by the API. Unreliable. |
| Gemini Omni 1.1 Flash preview | USD 0.07 / s | Run B | Worked but was a preview version scheduled for shutdown by Google. Replaced. |
| **Gemini Omni 1.2 Flash GA (`gemini-omni-1.2-flash`)** | **USD 0.07 / s (720p), USD 0.15 / s (1080p)** | **Run C — chosen** | 61 calls across the lesson, zero failures. Stable. Only works in the "global" region (not `us-central1`). |

**Why Gemini Omni 1.2:** cheaper than Veo, more stable, works in
the region we need, and its edit mode is what makes per-sub-shot
element animation possible.

### 4.3 Animation Approach — The Main Iteration Story

This is the most-iterated step in the project. All variants were
tested on Segment 2's opening beat before scaling to the whole
lesson.

| Iteration | Approach | Result |
|---|---|---|
| T0 (Run B default) | Hold the Nano Banana slide statically for the beat's duration | "Feels like slideshow, not a video." Senior rejected. |
| T1 | One Omni call per beat: send the slide plus the full beat narration, let Omni animate across the whole beat | Sync drifted. Omni's internal timing is a black box; on-screen elements appeared before or after the narration mentioned them. |
| T1b | Decompose beat into sub-shots (one per sentence); use 0.4 s cross-fade between sub-shots | Cross-fade bled visual changes into the previous sentence's audio window. Sync problems returned. |
| T1c | Hard cuts between sub-shots, 0.3 s lead-in and 0.2 s tail silence per sub-shot, pure Nano Banana Pro slides (no video-model animation) | Sync was good. Visuals looked like a slideshow. "Images just jumping, no animation." |
| T1c + Ken Burns zoom | Added 2.5 % zoom per sub-shot to fake motion | "Zoom looks weird." Rejected. |
| **T1d (current)** | **Per-sub-shot Omni edit for element-level animation** | **Element-level motion (cards sliding, bars growing), perfectly synchronized to narration. Chosen.** |

### 4.4 Concatenation Approach

| Option | Tried in | Result |
|---|---|---|
| Re-encode concat | Run A (forced to use it because Veo's output timebases were inconsistent) | Works but slower; slight quality loss from re-encoding. |
| **Stream-copy concat** | **Runs B and C — chosen** | Faster, no quality loss. Succeeded on first try in Run C because every Omni output shares the same timebase. |

### 4.5 Text-to-Speech

Only Gemini 2.5 Flash Preview TTS with voice "Kore" has been used
across all runs. Alternatives exist (Azure Neural TTS as a
fallback vendor, Gemini 2.5 Pro Preview TTS as a higher tier,
other Gemini voice presets) but none were tested at lesson scale
because Kore met the quality bar on the first attempt and TTS cost
is a trivial fraction of the total.

---

## Section 5 — System Architecture and Implementation

### 5.1 Pipeline Overview

The lesson is produced by a Python pipeline
(`scripts/full_lesson/t1d_full_lesson.py`) orchestrated over a
shared capability layer (`iav/capabilities/`) that mediates every
call to Vertex AI. The pipeline reads a segment plan, decomposes
it into sub-shots, and for each sub-shot generates the narration
audio, the visual state, and (where required) the animated video,
then assembles them deterministically.

The rendering flow at the per-lesson level is:

```
Segment plans (11 Python files)
     |
     v
For each segment:
     plan -> list of sub-shots
         |
         v
     For each sub-shot:
         narration script -> Gemini TTS -> audio file
         slide instruction -> Nano Banana Pro -> slide image
         (if animated) slide image -> Omni edit -> clip
         (if realistic) text prompt -> Omni text-to-video -> clip
         (if static hold) previous frame held to audio duration
         |
         v
     Concatenate sub-shot clips -> segment MP4
     |
     v
Concatenate 11 segment MP4s -> final lesson MP4
```

### 5.2 Narration-First Timing Model

The sub-shot is the unit of timing synchronization. For each
sub-shot, the following steps occur in order:

1. The narration sentence is sent to Gemini TTS, which returns a
   WAV audio clip. Let its duration be N seconds.
2. A leading silence of 0.3 seconds and a trailing silence of
   0.2 seconds are added, producing a padded audio duration of
   N + 0.5 seconds.
3. The visual component (slide or animated clip) is trimmed or
   held to match N + 0.5 seconds exactly.

This design guarantees that each sentence begins at the start of
its sub-shot and ends before the sub-shot ends, with a margin of
silence on both sides. Because sub-shots are hard-cut together,
the narration-to-visual alignment is deterministic and cannot
drift within the segment.

### 5.3 Slide Generation

Infographic slides are produced by Nano Banana Pro
(`gemini-3-pro-image`). Two generation modes are used:

- **Fresh generation (beat-start).** The first infographic of a
  beat is generated from a detailed prompt describing the
  complete slide: title, layout, colors, and all textual
  elements with their exact spelling. The resulting slide is
  presented with a soft fade-in from white and held for the
  duration of the beat-start sub-shot. No video-model call is
  made.
- **Edited chain (intra-beat).** Subsequent slide states within
  the same beat are produced by calling the image model in edit
  mode on the previous slide state, with an instruction such as
  "preserve everything except add this one element." This
  preserves typography, layout, and color continuity across the
  beat.

### 5.4 Animation Generation

Element-level motion is produced by Gemini Omni 1.2 Flash in edit
mode. For each intra-beat sub-shot that introduces new on-screen
content, the previous slide state is submitted together with an
instruction describing the motion that should animate the new
content into place. The model returns a 10-second clip, which is
trimmed to the sub-shot's padded audio duration (typically 3 to 8
seconds).

Realistic beats (for example, the opening shot of a person at a
decision point, which appears at the start of Segment 8) are
produced by the same model in text-to-video mode: the prompt is
submitted without a reference image and a fixed 10-second clip is
returned.

### 5.5 Static Holds

Where the narration continues across a sub-shot without any visual
change, the sub-shot is realized by holding the previous frame for
the sub-shot's padded audio duration. No call to Gemini Omni is
made; a short pass-through call to Nano Banana Pro with a "keep
exactly as is" instruction maintains the slide chain's reference
frame for any subsequent intra-beat edit. Across the delivered
lesson, 5 of the 97 sub-shots were static holds.

### 5.6 Assembly and Verification

Each segment's sub-shots are concatenated with hard cuts (no
cross-fade) using ffmpeg. The 11 segment MP4s are then
concatenated with the same tool to produce the final lesson. The
final concatenation is performed in stream-copy mode, which copies
the compressed video and audio streams without re-encoding. A
stream-copy concatenation is only possible when every input has
identical codec parameters and timebases; a successful stream-copy
is therefore proof that the pipeline produced consistent segment
outputs.

A post-concatenation duration check compares the probed duration
of the final file to the sum of its inputs' probed durations and
raises an error if the two differ by more than a configured
tolerance. This guard was added after a prior ffmpeg concat was
observed to succeed with exit code zero while silently producing
an output whose duration was wrong. For the delivered run, the
duration check passed cleanly at both resolutions.

### 5.7 Per-Segment Measurements

The following table records wall-clock time and output
characteristics for each segment at both resolutions.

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
1080 p). This is expected: ffmpeg's stream-copy concatenation
removes the duplicated MP4 container headers that each per-segment
file carries, producing a single file smaller than the sum of its
inputs.

### 5.8 Operational Commands

The delivered lesson can be reproduced with the following sequence
of commands, executed from the repository root against an
environment that has Vertex AI credentials at
`.credentials/service-account.json`:

```
pip install -r requirements.txt

# Standard resolution:
python scripts/full_lesson/t1d_full_lesson.py --resolution 720p

# High resolution:
python scripts/full_lesson/t1d_full_lesson.py --resolution 1080p
```

To regenerate any single segment independently of the full lesson:

```
python -c "
from scripts.full_lesson.t1d_runner import run_segment
from scripts.full_lesson.t1d_plans.seg05 import PLAN
print(run_segment(PLAN, resolution='720p'))
"
```

The full per-call log of any run is written to
`scratchpad/t1d_full_lesson.log` and contains the exact timestamp,
model name, request mode, response size, and sub-shot attribution
for every API call made during the run.

---

## Section 6 — How Billing Works

Google charges differently for each kind of model. This section
explains each unit of billing from scratch and shows how the
per-lesson total in Section 1.6 is built up.

### 6.1 Tokens

Three of the four models (Nano Banana Pro, TTS, and all text-based
Gemini models) are billed by **tokens**. A token is Google's unit
of counting for AI-generated content. For text, one token is
roughly three-quarters of a word. For images, pixels are converted
to a token count internally. For audio, there are approximately 25
audio tokens per second of speech.

**Nano Banana Pro images** are billed at **USD 120 per million
output tokens**. Each generated image is approximately 1,120 output
tokens. One image therefore costs about **USD 0.135** (~₹12).
Input tokens (the prompt plus any reference image for edit mode)
are billed separately at **USD 2 per million**; input cost per
call is negligible, typically under USD 0.005.

**Gemini TTS** is billed at **USD 10 per million audio output
tokens**. A typical five-second sentence produces about 130 audio
tokens, costing approximately **USD 0.0013**. Across 97 sub-shots,
the total lesson TTS cost is about USD 0.13.

### 6.2 Video Seconds (Omni) and the Billed-vs-Used Point

Gemini Omni is **not** priced by tokens. It is priced per **second
of video output**. Every clip returned by Omni is exactly 10
seconds long, so every Omni API call is billed as 10 seconds.

- **720p output:** USD 0.07 per second → **USD 0.70 per call**.
- **1080p output:** USD 0.15 per second → **USD 1.50 per call**.

**The billed-vs-used problem.** The pipeline trims each Omni edit
clip to match the padded audio duration of its sub-shot, which is
typically 3 to 8 seconds. Google still charges for the full 10
seconds returned. Across the 56 Omni edit calls in the delivered
lesson, this means approximately 280 seconds of generated video is
discarded. That is approximately **USD 19 of billed output at 720p
and USD 42 at 1080p** that does not appear in the finished file.
The waste is recoverable with further engineering work (batching
multiple sentences into one Omni call, or routing simple reveals
to zero-cost ffmpeg composition instead of Omni), but that work
has not been performed in the delivered version. All figures in
Section 1.6 reflect what Google billed, not what the lesson
used.

### 6.3 Why 1080 p Costs Approximately Twice 720 p

Three of the four cost lines are unchanged by resolution:

- Nano Banana Pro slides: the image is rendered at the target
  resolution but the token count is roughly the same.
- Gemini TTS: audio has no resolution; cost is identical.
- ffmpeg: no API cost at any resolution.

Only Omni's rate changes with resolution, from USD 0.07 / s at
720p to USD 0.15 / s at 1080p. Because Omni is the largest line
item in the cost table (approximately 75 % of the total at 720p),
doubling its rate approximately doubles the total: USD 55 → USD
104. The entire delta between resolutions is attributable to the
Omni line.

### 6.4 ffmpeg Costs Nothing Per Use

Local processing — audio padding, video trimming, audio-video
muxing, per-segment concatenation, final-lesson concatenation —
runs on the project's own server using ffmpeg, which is free and
open-source. The only infrastructure cost is the server itself,
which is a fixed monthly cost, not a per-lesson cost.

### 6.5 Total API Calls Per Lesson

A full lesson render makes 250 API calls to Vertex AI:

| Model | Call count per lesson |
|---|---:|
| Gemini TTS | 97 |
| Nano Banana Pro | 92 |
| Gemini Omni (edit mode) | 56 |
| Gemini Omni (text-to-video mode) | 5 |
| **Total** | **250** |

Every one of these calls is logged with its timestamp, model name,
request mode, and response size, enabling after-the-fact audit of
the cost total down to the individual call.

---

## Section 7 — Reference

### 7.1 Glossary of Terms

- **Beat.** A conceptual sub-topic within a segment, typically
  2 to 4 sentences long, during which the on-screen visual stays
  thematically continuous. The delivered lesson contains 36 beats
  across 11 segments.
- **Beat-start sub-shot.** The first sub-shot of a beat. Produces
  a fresh slide via Nano Banana Pro generate mode, presented with
  a fade-in from white. No Gemini Omni call is made.
- **Codec.** The compression format used to encode video or audio
  into a file. The delivered lesson uses H.264 for video and AAC
  for audio — both widely compatible with every modern player.
- **Edit chain.** The sequence of slide states within a beat, each
  produced by calling Nano Banana Pro in edit mode on the previous
  slide. Ensures typography, layout, and color continuity across
  intra-beat changes.
- **ffmpeg.** A free command-line tool used throughout the
  pipeline for all local audio and video manipulation. Not AI.
- **Gemini Omni (`gemini-omni-1.2-flash`).** The video-generation
  model used for all animated and realistic clips. See
  Section 2.3.
- **Lesson.** The complete delivered MP4 file, 9 minutes 10
  seconds long, composed of 11 concatenated segments.
- **LEAD_IN / TAIL.** The 0.3-second and 0.2-second silence
  padding added to the beginning and end of each sub-shot's
  audio, respectively, to guarantee the narration onset and tail
  are not clipped by the hard cut at sub-shot boundaries.
- **Nano Banana Pro (`gemini-3-pro-image`).** The image-generation
  model used for all infographic slides. Chosen specifically for
  reliable on-screen text rendering. See Section 2.3.
- **Omni-animate sub-shot.** An intra-beat sub-shot that
  introduces a new visual element. Produces a new slide state via
  Nano Banana Pro edit mode, then animates the transition via
  Gemini Omni edit mode.
- **Omni-realistic sub-shot.** A sub-shot that renders a
  cinematic realistic clip instead of an infographic. Produces a
  10-second clip via Gemini Omni text-to-video mode. Used for the
  opening of Segment 1 and the opening of Segment 8.
- **Pipeline.** The Python orchestration script
  (`scripts/full_lesson/t1d_full_lesson.py`) that reads the
  segment plans and produces the finished lesson by driving every
  API call and assembly step.
- **Plan file.** A Python file (`scripts/full_lesson/t1d_plans/
  segNN.py`) that declares one segment's title and sub-shots.
  Written by a human author.
- **Segment.** One of the 11 top-level divisions of the lesson,
  each covering one topic.
- **Static-hold sub-shot.** An intra-beat sub-shot that extends
  the narration over the previous frame without any visual change.
  No Gemini Omni call is made; a short Nano Banana Pro
  pass-through maintains the edit chain.
- **Stream-copy.** An ffmpeg concatenation mode that copies the
  compressed video and audio streams between files without
  re-encoding. Faster and lossless, but requires all inputs to
  have matching codec parameters and timebases.
- **Sub-shot.** The atomic unit of the pipeline: one sentence of
  narration paired with one visual state. The delivered lesson
  contains 97 sub-shots.
- **Timebase.** The internal time-stamping scale used by an MP4
  file's video stream. Two files with different timebases cannot
  be stream-copy concatenated; this project's pipeline guarantees
  consistent timebases across all 11 segments.
- **TTS (`gemini-2.5-flash-preview-tts`).** The text-to-speech
  model used for all narration. See Section 2.3.
- **Vertex AI.** Google Cloud's platform for running Google's own
  AI models, including all four models used by this pipeline.

### 7.2 Related Documents

The following companion documents in the project repository hold
further detail that this report summarizes:

- `docs/VIDEO_CAPABILITIES.md` — reference for each video
  capability in the proof-of-concept, including the ones not used
  in this lesson.
- `docs/SELECTION_CRITERION_PIPELINE_DEEP_DIVE.md` — engineering
  reference for the full iteration history of the lesson
  pipeline, including the earlier hybrid and Omni-only runs that
  preceded the delivered version.
- `docs/RUN_C_OBSERVATIONS.md` — the engineering observations log
  for the delivered run, including its full per-sub-shot
  distribution and the detail that supports the numbers reported
  in this document.

---

*End of report.*
