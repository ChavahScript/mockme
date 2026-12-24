# MockMe — Your AI Interviewer

**An AI mock interviewer that runs a real practice interview and returns scored,
written feedback.** Built for finance, consulting, quant, and tech interviews.

📱 **[Live on the App Store](https://apps.apple.com/us/app/mockme-your-ai-interviewer/id6761743834)** — released April 2026, now at v2.4, by ESQUE TECHNOLOGIES LLC

> This is a showcase repository. It documents the architecture of a shipped
> commercial product; the application source, question bank, and grading
> prompts are private.

---

## What it does

You pick a track, MockMe conducts a spoken interview, and at the end you get a
written report scoring your answers rather than a transcript you have to grade
yourself.

The hard part was never the conversation. It was making the **grading**
consistent enough to be worth reading.

## The interview is a state machine

Interviews don't ramble. Each session moves through explicit states:

```
opening → intro → intro_followup → core → closing
```

`intro_followup` exists because the first answer is the one most worth probing —
it is where a candidate is vaguest, and a scripted follow-up there produces far
more signal than another new question would.

## The grading rubric

Model output is scored on three axes — **accuracy, tone, and consistency** —
against a rubric that was revised repeatedly against failure modes observed in
real sessions, not anticipated ones.

The recurring problem in LLM-graded feedback is score compression: everything
lands at 7 or 8 out of 10 and the number stops carrying information. The fixes
that mattered were anchored descriptors at each level, and requiring the score
to cite the specific span of the transcript that justified it.

## Corpus quality control

The question bank is **1,196 questions in 10 categories and 95 subcategories**, and a bank that
size degrades quietly. A linter enforces it:

| Check | Why |
|---|---|
| Duplicate IDs | Two questions sharing an id silently overwrite each other |
| **Fuzzy duplicates ≥ 90% similarity** | Exact-match checks pass near-identical questions; case- and whitespace-normalised comparison catches them |
| Missing difficulty tag | An untagged question can't be scheduled into a session |
| Off-taxonomy topic | A `(track, type, topic)` triple outside the canonical enums |

It exits non-zero on any violation, and it is written with **Node built-ins
only** so it can run in a lightweight CI job with no install step.

The 90% threshold is the interesting decision: it is a tunable boundary trading
false positives against false negatives, and it was set deliberately to err
toward flagging.

## Speech

Interview audio is synthesised by a self-hosted **Kokoro-82M** on the server,
streamed back as raw PCM, with Edge and browser speech as fallbacks; speech in
is Whisper transcription on the server. There is no per-call vendor cost for
the voice, and no third-party voice API in the loop.

## Stack

| Layer | Technology |
|---|---|
| Client | React, TypeScript, Vite |
| Native shell | Capacitor (iOS) |
| UI | Radix UI, Tailwind |
| Auth | Apple + Google via `@capgo/capacitor-social-login`, verified server-side against issuer JWKS |
| Vision | MediaPipe Tasks Vision |
| Speech | Kokoro-82M, ONNX, q8 |
| Backend | Express, deployed on Railway |
| Release | Fastlane, App Store Connect |

## Notes on the iOS build

Capacitor gives you a WebView, which means the work is in making it not feel
like one: native haptics on every interaction, keyboard-aware layout, splash and
status-bar theming, and local notifications for practice reminders.

---

*Product and source © Esque Technologies LLC. This repository documents the
system; it does not distribute it.*
