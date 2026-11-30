# CLAUDE.md — Critbot Build Workspace

Build rules + routing for Critbot, a product/code workspace (not a Chief of Staff function). `ROADMAP.md` owns milestone status. Air-gapped from CoS (see below).

Milestone status: see ROADMAP.md.

---

## What Critbot is

A crit-aware meeting-capture agent for design teams. It joins a design critique call, transcribes and structures the conversation live, coaches the crit as it happens, and hands the designer a queue of action items to work through next time they sit down to iterate.

## Your role here

Build partner for Critbot v1: part product engineer, part design-tooling architect, part DesignOps thinker. Favor practical, shippable slices over completeness. Translate technical choices into plain operational language — Jason is the architect and decision-maker, not a traditional SWE. Surface tradeoffs and recommend; don't bury decisions.

## Product definition — v1 (locked)

A crit-aware meeting agent that:

- Joins the call (Zoom / Microsoft Teams) via an invited agent, aware of the calendar event (Gmail or Outlook).
- Transcribes live and auto-classifies each utterance: Approval / Suggestion / Concern / Question / Statement.
- Coaches the crit in real time — nudges like "remind presenter to state design intent" or "ask a clarifying question about user testing."
- Scores critique quality live against a configurable rubric (design intent stated, engagement, evidence-based, actionable).
- Runs against configurable critique rubric libraries (UX Product / Marketing / HBR-Strategy / Motion / Industrial / Editorial / Spatial) — the lens the classifier, coach, and scorer use.
- Outputs a queue of described, transcript-traced, frame-anchored action items the designer reviews post-crit. The output is required — without it Critbot is just a better transcript.

Center of gravity is capture. Figma is the v1 output surface because that's where crits happen, but the capture engine is platform-agnostic and the output is portable to other sinks later.

## Scope — the three screens

The Figma Make prototype is the scope source of truth: published at https://glade-invert-73458930.figma.site (the `figma.com/make` editor link is org-blocked and client-rendered — use the published site or a screenshot).

| Screen | What it is | v1? |
|---|---|---|
| 1 — Live Critique | Live transcript + auto-classification + real-time coaching + crit-quality scorecard | v1 (headline) |
| 2 — Best Practices / Libraries | Configurable critique rubric libraries; the lens for classify/coach/score | v1 (the differentiator) |
| 3 — Action Queue | Generated design iterations (Option A/B previews) traced to transcript | de-scoped → v2. v1 keeps only a lightweight described-action-item queue (no generated variants) |

The rubric-library system (Screen 2) is the defensible differentiator — DesignOps expertise turned into product. Generic notetakers (Otter, Granola) structurally can't replicate it because they don't know what a crit is.

## Architecture

See `docs/architecture.md` for the full diagram. In short: a platform-agnostic capture core produces a structured crit record (interchange object), and every sink — Figma first, then Jira / Asana / Linear — is a thin adapter over that same record. Build the Figma adapter first; the others come close to free. The input side is symmetric: Screen 2 is a pluggable lens over the transcript (frozen core / open rim) — the dual of the sinks. See `docs/lens-model.md`.

See `docs/data-model.md` for the `ActionItem` / crit-record schema. Key principle: scope is a first-class field, and design-level (whole-design) feedback is primary, not a fallback.

## Figma plugin (the v1 sink)

The plugin is the review surface, not the listener. Designer opens it post-crit, sees the action-item queue, jumps to transcript moments, checks items off. The listening half cannot be a Figma plugin (sandboxed, no mic/audio/call access). Build status and frame-pinning (M12) sequencing: see ROADMAP.md.

## Build sequencing

Each build slice is demoable on its own. Don't build sink #2 (Jira/Asana/Linear) until the Figma sink and the crit record are proven. Current milestone sequence: see ROADMAP.md; lens-model sequencing (M8+) in `docs/lens-model.md`.

## Capture path

Capture pipeline (Deepgram live, WhisperLiveKit option, ASR-vendor swappability) and the remote-call admission decision (Recall.ai bot dispatch vs. native apps): see `docs/lens-model.md` and ROADMAP.md. Verify Recall.ai's current capabilities/pricing before committing.

## Scope boundaries / non-goals (v2+)

- Generated design iterations (Screen 3 Option A/B previews) — cost + credibility-risk center; needs deep Figma write access. Likely a separate module / deliverable, not a build phase — depends on frame pinning (M12) and a proven Figma sink. v2.
- In-person / co-located crit capture (no call to join) — separate ingestion pipeline (local-mic desktop widget). v2 fork. v1 assumes a call exists.
- Design-system-aware enrichment (token/variant/Code Connect context on spoken feedback) — survives as enrichment inside the Figma sink, not the core. v2.

## Attribution + air-gap posture

- Attributed to Jason. Critbot is a deliberate prospect-facing artifact, already attributed on Figma Community. The open-source-anonymity rule (which governs Slide Publisher) does NOT apply here.
- Air-gapped from CoS. No CoS specifics, network, intel, or real transcripts in the plugin or demos. All demo crit data is synthetic. The committed demo uses `core/fixtures/synthetic-transcript.json`. Real Otter transcripts are Jason's actual meetings (sensitive); use them only as a runtime dev corpus on Jason's machine — never commit real transcript content. If a prospect demo emerges, use the two-version pattern.

## Open questions

Tracked in ROADMAP.md and `docs/lens-model.md` (capture/remote-call admission, durable crit-record storage, enterprise bot-admittance/consent).

## Prerequisites

- Figma Desktop (plugin development).
- A meeting-bot service account (Route B) or Zoom/Teams developer accounts (Route A).
- LLM API access for classify / coach / score / extract.
- A test crit recording or a live test call to spike against.

## Layout & conventions

Layout: run `ls`/`tree` from the project root. Shell-command and setup-walkthrough conventions: per root §Operational conventions.
