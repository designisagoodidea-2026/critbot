# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Design teams running a critique. The person operating Critbot is usually the facilitator or the presenter. During the crit they glance at it; after the crit the presenter reviews what it captured.

## Product Purpose

Critbot listens to a design critique, transcribes and diarizes it, classifies each comment (approval, suggestion, concern, question, statement), scores the crit against a chosen critique library, and coaches the room while it happens. Afterward it hands the designer a queue of action items traced to the transcript, reviewed in a Figma plugin. Without the action-item output it is just a better transcript.

## Positioning

The critique libraries are the differentiator: DesignOps knowledge about what a good crit is, turned into the lens the classifier, scorer and coach use. Generic notetakers do not know what a crit is.

## Operating Context

- Critbot is a utility in the background of a crit, never the foreground. The crit is the event; Critbot must not compete with it for attention.
- The live page runs in several places: a second window beside Zoom or Figma, a shared view (screen share, possibly multiplayer), possibly a panel inside Figma, a menubar popover or a desktop app later. It must read at a glance in a narrow panel and hold up in a wide shared view.
- Light by default; a dark version follows the operating system setting (owner decision, 2026-11-30).
- Screens: Team crits (`core/live/sessions.html`) is home, with Start new crit, Libraries and Roster. The crit room (`index.html`) is where a crit runs. The Figma review plugin (`figma-plugin/ui.html`) is where the designer works through action items afterward.
- The crit room is modelled on a video call: the design under critique on stage, people beside it, recording in a bottom bar. Inside Zoom, Meet or Teams the same split maps onto their app surfaces (a shared main stage and a private side panel); video stays the platform's.
- People who join with their own account are named by the platform. A shared room is one microphone with several voices: diarization separates them, Critbot guesses who each is, and a person confirms once per voice (owner direction, 2026-11-30).
- `/live/?demo` is a sample crit with generated people (synthetic, labelled as such) and a Speaking as picker, so one presenter can voice every participant in a demo.

## Capabilities and Constraints

- Static HTML pages served by a small Node relay (`core/live/relayHttp.js`); no build step, no framework. Shared CSS is served from `core/live/`.
- Feedback is about the whole design by default. The facilitator does not mark comments on the design during a live crit (owner decision, 2026-11-30: too many errors for the benefit). Anchoring happens after the crit, on action items (their `targets`), in the Figma plugin.
- Open idea, for when every reviewer has Critbot open (a meeting app or Figma): an opt-in pointing tool the speaker selects to point at a spot or area while talking, attached to their own comment.
- Capture is audio only today. Showing the design needs a Figma link; seeing the call's shared screen or video would need a meeting bot or a platform app. Voice enrolment for room guesses does not exist yet.
- The Figma plugin UI must be a single self-contained HTML file.
- Microphone capture requires consent from everyone in the room. The owner decided (2026-11-30) that the UI does not carry a standing consent notice; consent is handled by the people running the crit.
- Deployed to Railway via `scripts/deploy.sh`.

## Brand Commitments

- Name: Critbot.
- Owner's visual brief (2026-11-30): sophisticated and Swiss, timeless and classic, strong typography, unpretentious, clear, calm and rational, with strong alignment and high taste.

## Evidence on Hand

All demo crit data in the repo is synthetic. There are no customers, testimonials or metrics to show.

## Product Principles

- Background, not foreground: the crit owns the room's attention.
- Readable in one glance at any width.
- Every coaching cue and score traces back to something said.
- Plain language in the product's own terms.

## Accessibility & Inclusion

Meaning is never carried by colour alone; keyboard operable; WCAG AA contrast.
