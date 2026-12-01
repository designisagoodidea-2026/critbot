---
name: Critbot
description: A calm Swiss product UI for listening to design critiques; one grotesk, white surfaces on a soft grey ground, a crit room shaped like a call, red only for recording.
colors:
  ground: "#f3f4f6"
  panel: "#ffffff"
  sunk: "#f6f7f8"
  ink: "#111214"
  ink-2: "#565a61"
  ink-3: "#74787f"
  border: "#e3e5e9"
  line: "#8d9199"
  red: "#d52b1e"
  red-tint: "#fbe9e7"
  on-red: "#ffffff"
  k-approval: "#1f7a46"
  k-approval-bg: "#e6f3ec"
  k-suggestion: "#1f56c2"
  k-suggestion-bg: "#e8eefb"
  k-concern: "#a84a00"
  k-concern-bg: "#fbeee2"
  k-question: "#6a3fb5"
  k-question-bg: "#f0eafa"
  k-statement: "#565a61"
  k-statement-bg: "#eef0f2"
  ground-dark: "#0d0e10"
  panel-dark: "#17181b"
  sunk-dark: "#1e2024"
  ink-dark: "#eceef1"
  ink-2-dark: "#a6abb3"
  ink-3-dark: "#8a8f97"
  border-dark: "#2a2d32"
  line-dark: "#666b73"
  red-dark: "#ff5545"
  red-tint-dark: "#3a1714"
  k-approval-dark: "#5fd197"
  k-approval-bg-dark: "#15301f"
  k-suggestion-dark: "#8cb1ff"
  k-suggestion-bg-dark: "#17233d"
  k-concern-dark: "#ffad66"
  k-concern-bg-dark: "#3a2413"
  k-question-dark: "#c2a1ff"
  k-question-bg-dark: "#2a1f40"
  k-statement-dark: "#b3b8bf"
  k-statement-bg-dark: "#24272b"
typography:
  display:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    lineHeight: 1.2
  title:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 700
    lineHeight: 1.3
  section:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.45
  body-sm:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.3
    fontFeature: "tnum"
rounded:
  small: "4px"
  control: "6px"
  well: "8px"
  panel: "10px"
  pill: "999px"
spacing:
  "4": "4px"
  "8": "8px"
  "12": "12px"
  "16": "16px"
  "20": "20px"
  "24": "24px"
  "32": "32px"
  "64": "64px"
  gutter: "24px"
  gutter-narrow: "12px"
  frame: "1200px"
  side-panel: "380px"
components:
  button:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "34px"
  button-hover:
    backgroundColor: "{colors.sunk}"
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "34px"
  button-small:
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 10px"
    height: "26px"
  button-record:
    backgroundColor: "{colors.red}"
    textColor: "{colors.on-red}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: "0 22px"
    height: "42px"
    width: "96px"
  button-record-on:
    backgroundColor: "{colors.red-tint}"
    textColor: "{colors.red}"
    rounded: "{rounded.pill}"
  input:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "34px"
  nav-link:
    textColor: "{colors.ink-2}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.control}"
    padding: "6px 10px"
  nav-link-active:
    backgroundColor: "{colors.sunk}"
    textColor: "{colors.ink}"
  panel:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.panel}"
    padding: "16px 20px 20px"
  side-panel:
    backgroundColor: "{colors.panel}"
    width: "{spacing.side-panel}"
  control-bar:
    backgroundColor: "{colors.panel}"
    padding: "12px 20px"
  stage:
    backgroundColor: "{colors.sunk}"
    rounded: "{rounded.panel}"
  hud-lights:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "8px"
  kind-pill:
    backgroundColor: "{colors.k-statement-bg}"
    textColor: "{colors.k-statement}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 8px"
    height: "22px"
  kind-pill-approval:
    backgroundColor: "{colors.k-approval-bg}"
    textColor: "{colors.k-approval}"
  kind-pill-suggestion:
    backgroundColor: "{colors.k-suggestion-bg}"
    textColor: "{colors.k-suggestion}"
  kind-pill-concern:
    backgroundColor: "{colors.k-concern-bg}"
    textColor: "{colors.k-concern}"
  kind-pill-question:
    backgroundColor: "{colors.k-question-bg}"
    textColor: "{colors.k-question}"
  state-pill:
    backgroundColor: "{colors.sunk}"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 9px"
    height: "22px"
  state-pill-recording:
    backgroundColor: "{colors.red-tint}"
    textColor: "{colors.red}"
  name-chip:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 10px"
    height: "26px"
  video-tile:
    rounded: "{rounded.well}"
    width: "132px"
  avatar:
    backgroundColor: "{colors.sunk}"
    textColor: "{colors.ink-2}"
    rounded: "{rounded.pill}"
    size: "28px"
  segmented:
    backgroundColor: "{colors.sunk}"
    rounded: "{rounded.well}"
    padding: "2px"
  segmented-option-active:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    height: "28px"
---

# Design System: Critbot

## Overview

**Creative North Star: "The Quiet Instrument Panel"**

Critbot is a utility that sits beside a design critique, never in front of it. The system reads as a calm Swiss product: one Helvetica Neue grotesk carrying all hierarchy through weight and size, white surfaces with 1px hairlines, and a soft grey ground. Inside any surface, content is divided by hairline rows rather than further boxes. Density is moderate and even, sized for a glance from a second window and still legible in a wide shared view.

Two shapes of screen share that material. The crit room is modelled on a video call: a full-viewport frame with a slim top bar, the design under critique on a stage, Critbot's read of the crit in a right side panel, and recording centred in a bottom control bar. The stage belongs to the design; Critbot's live read shrinks to a pill of traffic lights in the stage's corner. Team crits, Libraries and Roster are framed pages: a white toolbar with pill tabs, a page head, and white rounded panels stacked on the grey ground.

Colour is almost entirely neutral. The five comment kinds each own a soft tinted pill, and that tint family is the only chromatic texture on the page. Red is a signal, not a brand colour: it marks recording and nothing else. Dark mode follows the operating system and keeps every role, swapping the grey ground for near-black and the surfaces for a slightly raised charcoal. An earlier ledger version, hairline rules on bare white with no panels, was rejected by the owner as reading "less like a digital product and more like a ledger"; panels, rounded controls and pills are the correction and are load-bearing.

**Key Characteristics:**
- One grotesk (Helvetica Neue), hierarchy from weight 700 against 400 and five sizes.
- White surfaces with 1px hairlines on a soft grey ground; hairline rows inside.
- Rounded controls (6px); pills (999px) for tabs' state, kinds, counts, recording state and Start/Stop.
- Comment kinds as tinted pills that always carry their word.
- Red reserved for recording.
- The crit room is a call: stage, side panel, bottom control bar; shadows only on what floats over the stage.
- Dark follows the OS, with an explicit `data-theme` override.

## Colors

A neutral grey-and-white product palette with one signal red and five soft kind tints.

### Primary
- **Signal Red** (red): the Start recording button fill, and the recording state everywhere it shows: red text on the pale tint in the Stop button and in the top bar state pill, with its dot. Its scarcity is what makes "we are recording" unmistakable.
- **Pale Signal** (red-tint): the background of the Stop button and of the state pill while recording.

### Secondary
- **Comment kind pairs** (k-approval, k-suggestion, k-concern, k-question, k-statement, each with a `-bg` tint): deep text on a pale tint of the same hue. Approval green, suggestion blue, concern amber, question violet, statement grey. The same hues tint speaker avatars, cycled by speaker index.
- **Status uses of the kind hues, always with a word:** approval green fills met scorecard checks on the crit record, badges the participant tile that spoke recently ("Spoke recently") and marks "Speaking" in People; suggestion blue rings the tile Critbot is attributing speech to in the sample crit (with a "Speaking as" badge).
- **HUD traffic lights** (local to the HUD, not tokens): go green #23874c and wait amber #b7791f, one per criterion, each at least 3:1 on the white capsule; dark mode lifts them to #4cc38a and #f0b429.

### Neutral
- **Soft Grey Ground** (ground): the page background behind panels on the framed pages.
- **Panel White** (panel): toolbar, top bar, panels, side panel, control bar, HUD, buttons and inputs.
- **Sunk Grey** (sunk): the empty stage, wells, attribution wells, row hover, active tab, segmented track, idle state pill.
- **Ink** (ink): primary text, the primary button fill, the placing hint toast, selection background.
- **Ink 2** (ink-2): secondary text, inactive tabs, captions; about 7:1 on panel.
- **Ink 3** (ink-3): timestamps, placeholders, empty states, interim speech; 4.5:1 on panel, so keep it on panel, not on ground.
- **Hairline** (border): surface outlines, row and region dividers, button borders.
- **Control Line** (line): input and select borders, unmet quality rings, the top bar title separator; 3:1 for non-text contrast.

### Named Rules
**The Red Means Recording Rule.** Red appears only on the Start/Stop control and the recording state pill. Errors, destructive actions and emphasis use something else.

**The Word Beside The Tint Rule.** A tint never stands alone: every kind pill prints its word, every avatar sits beside a name, every met check sits beside its label, every speaking ring carries its badge. The resting HUD capsule is the one place lights appear without words: its accessible label carries the count, and one click slides every light's criterion out beside it. Colour is never the only carrier of meaning.

## Typography

**Display Font:** Helvetica Neue (with Helvetica, Arial, sans-serif)
**Body Font:** the same family

**Character:** A single neutral grotesk set tight in headings and plain in body. Hierarchy comes from bold against regular and from size steps, never from a second face, uppercase tracking or colour.

### Hierarchy
- **Display** (700, 1.5rem, 1.15, -0.015em): the page title in the page head of framed pages ("Team crits"). One per page. The crit room has no Display; its title sits in the top bar at Title size.
- **Headline** (700, 1.125rem, 1.2): library names on library cards, the empty-stage prompt.
- **Title** (700, 0.9375rem, 1.3): the wordmark, the crit title in the room's top bar (ellipsised on one line), crit titles in lists.
- **Section** (700, 0.8125rem, 1.3): panel header labels, side panel tabs when active, speaker names, scorecard labels.
- **Body** (400, 0.9375rem, 1.45): transcript text on framed pages (1rem at 1000px and wider), the Start/Stop label in the control bar. Long prose (comparison analysis, policy text) caps at 68ch.
- **Body small** (400, 0.8125rem, 1.45): controls, tabs, status lines, table cells, transcript text in the room's side panel.
- **Label** (500, 0.75rem, tabular numerals): kind pills, the state pill, the open HUD, People group headings, table headers, timestamps, counts, name chips.

### Named Rules
**The Tabular Time Rule.** Every timestamp, timer, count and score uses tabular numerals so columns of numbers hold still while the crit updates.

## Layout

**Framed pages (Team crits, Libraries, Roster).** A centred frame, `min(1200px, 100% - 2 x gutter)`, shared by the toolbar and the page. The toolbar is a full-width white strip with a bottom hairline, minimum 56px tall, holding the wordmark and pill tabs (Team crits, Libraries, Roster). The page head sets the title and status on the left and the page's one primary action on the right ("Start new crit" on Team crits, which opens the New crit form as a panel in place, not a new page). When the calendar says a crit is on now, it leads the Team crits list as a row on the approval tint: a white "Now" pill with a softly pulsing green dot (still under reduced motion), the crit name, its times and invitees, and a small primary "Join" that opens the crit room. Green, not red: the calendar says it is on, not that anyone is recording. Panels stack 16px apart. Libraries use a three-column grid, two below 900px, one below 640px.

**The crit room.** A full-viewport grid: top bar, main, control bar, with the page itself not scrolling. The top bar is unframed (8px by 20px padding) and holds only the wordmark (linking home to Team crits), a hairline slash, the crit title, the state pill and the timer; there is no navigation. Main splits into the stage and a fixed 380px side panel with a left hairline. The stage pads 16px and stacks the design canvas (filling the height) over a row of participant tiles, 12px apart. The control bar is a three-column grid (status left, Start/Stop centred, sample controls right), 12px by 20px, with a top hairline. At 900px and narrower the room scrolls, the side panel drops under the stage, the canvas fixes to 42vh, the control bar sticks to the bottom and its right column hides. At 560px the stage pads 12px and the presenter tile keeps its pinned place as the tile row scrolls.

Spacing runs on a 4px base, mostly 8, 12, 16, 20 and 24. Panels pad 16px top, 20px sides and bottom. At 640px and narrower the gutter drops to 12px, panels pad 14px, and controls grow to 40px tall for touch.

## Elevation & Depth

Depth is tonal on the page and shadowed only over the stage. Three planes do the work everywhere: grey ground (or the sunk stage), white surface with a 1px hairline, and the sunk grey well inside a surface. In dark mode the order holds. Things that float over the design (the HUD) take soft ambient shadows so they separate from whatever design is underneath, which may be any colour.

### Shadow Vocabulary
- **Control contact** (`box-shadow: 0 1px 1px rgb(0 0 0 / .04)`): resting buttons.
- **Segment lift** (`box-shadow: 0 1px 2px rgb(0 0 0 / .08)`): the selected option of a segmented control.
- **HUD float** (`box-shadow: 0 2px 8px rgb(0 0 0 / .10)`): the resting traffic-light capsule.
- **Card float** (`box-shadow: 0 8px 24px rgb(0 0 0 / .14)`): the open HUD.
- **Popover** (`box-shadow: 0 12px 32px rgb(0 0 0 / .14)`): the voice popover.

### Named Rules
**The Flat Panel Rule.** Panels, the side panel, the top bar and the control bar separate by tone and a hairline, never by a drop shadow.

**The Over The Stage Rule.** A shadow means "this floats over the design". Nothing that sits on the ground or in the side panel takes one beyond the control contact and segment lift.

## Shapes

Corners scale with the size of the thing. Panels, the stage canvas, the open HUD and popovers are 10px; wells, segmented tracks, video tiles and room boxes are 8px; buttons, inputs and tabs are 6px; small text buttons 4px. Anything that is a status or a label is a full pill: kind labels, the state pill, counts, the library domain tag, name chips, video captions, the resting HUD capsule, the placing hint and Start/Stop. Avatars, traffic lights and scorecard marks are circles. The wordmark is a 14px ink square with a 3px radius beside the word.

## Components

### Buttons
Quiet and solid; one weight of importance per row.
- **Shape:** gently rounded (6px), 34px tall, weight 500.
- **Default:** white with a hairline border and a contact shadow; hover fills sunk grey.
- **Primary:** ink fill, white text, weight 700; hover drops to 88% opacity. One per area: "Start new crit", "Open crit room", "Show design", "Analyze the difference", "Save roster and policy".
- **Small:** 26px tall, label size, used inside rows.
- **Text button:** borderless, label size, ink-2, sunk hover; Cancel beside a primary, Rename in People; in transcript rows it appears on hover or focus (always on touch).
- **Disabled:** 45% opacity.

### Start / Stop (signature)
A red pill (999px), at least 96px wide, with an 8px white dot before the words "Start recording". In the room's control bar it is centred and grows to 42px tall with 22px side padding and Body-size text. While recording it becomes red text on the pale red tint and the dot squares off (1px radius) into a stop mark.

### State pill
A 22px pill in the top bar beside the crit title: empty while idle (the Start recording button already says so), "Sample crit" in ink-2 on sunk grey with a hairline ring in the sample crit, "Recording" in red on red-tint with a 6px red dot. A bold tabular timer follows it while recording.

### Navigation
- **Toolbar tabs (framed pages):** pill tabs, body-small ink-2, 6px radius, 6px by 10px padding. Hover and the current page fill sunk grey; the current page is also ink and bold. Tabs wrap to their own row below the wordmark at 640px and narrower. There is no Settings item anywhere.
- **Side panel tabs (crit room):** Transcript and People in the same tab style on a row with a bottom hairline; the selected tab is sunk, ink and bold. People carries a light tabular count.
- **Room top bar:** the wordmark is the only way out, back to Team crits.

### Segmented control
A sunk track (8px radius, 2px inset, hairline border) holding 28px options; the selected option is a white chip with the segment lift shadow and bold ink text. Used for "All crits / Crits I was in".

### Chips
- **Kind pill:** 22px tall, 8px side padding, label size weight 500, capitalised word, deep kind colour on its tint. A pending kind is ink-3 text inside a hairline ring with no fill.
- **Count pill:** label size, bold, tabular, on sunk grey.
- **Name chip:** a 26px pill, white with a hairline border, label size, for confirming who a shared-room voice is; hover darkens the border to Control Line; Critbot's likely guess has an ink border and bold text.

### Cards / Containers
- **Panel:** white, 10px radius, 1px hairline, 16px 20px 20px padding, 16px apart. Every panel opens with a header row: a Section-size bold label, optional ink-2 status, right-aligned actions or counts.
- **Rows inside surfaces:** transcript, scorecard, crit list, People and libraries separate items with a 1px hairline, not more boxes. Rows hover to sunk grey.
- **Room box (People tab):** a shared room is an 8px hairline box holding a wide photo, a hint line and one row per voice, each with its first quote and name chips.

### Inputs / Fields
34px tall, 6px radius, white fill, Control Line border (stronger than the panel hairline for 3:1), body-small text, ink-3 placeholder. Optional fields mark "optional" in ink-3 label size after the label. Focus everywhere is a 2px suggestion-blue outline offset 2px. Labels sit above in forms and inline in toolbars, ink-2 at body-small.

### Stage (signature)
The design under critique fills a sunk canvas with a 10px radius and a hairline. Empty, it centres a Headline prompt and a labelled Figma link field with a primary "Show design". Loaded, it holds a Figma embed or an image, and nothing sits over the design except the HUD in its corner. Comments are about the whole design; anchoring feedback to frames happens after the crit, on action items, in the Figma plugin.

### Heads-up display (signature)
At rest, a slim white capsule in the stage's top-left corner (hairline, HUD float shadow) holding only traffic lights stacked vertically: one 9px dot per rubric criterion on a 15px row with 8px between, green when met, amber when not yet met, no text. Opening it (a click, or a criterion flipping) slides each criterion's name and Critbot's short read of it ("Intent framed early", "7 participants") out to the right of its own light, on the same line, so the lights never move; the capsule squares to a 10px radius and takes the card float shadow. Names are ink and bold when met, ink-2 when not; the read is ink-3. A flipped criterion is underlined. It opens itself for about 6 seconds when a criterion flips and stays open while hovered; opening by hand keeps it open until the next click outside. The text slides at 200ms ease-out, and not at all under reduced motion.

Critbot reports how the crit is going; it does not suggest what to ask next. No coaching nudge appears in the room.

### Video tiles (sample crit)
Participant tiles sit in a row under the stage: 16:9 photos, 8px radius, 132px to 220px wide (a shared room tile runs wider). The presenter, who owns the design, leads the row with a slightly wider tile captioned "presenting" and stays pinned at the left edge while the row scrolls; nothing floats over the design. Captions and badges are small bold pills on a dark scrim or in a kind colour over the photo. Real video belongs to the meeting platform; these exist only in the sample crit.

### Transcript row (signature)
A grid of a 28px avatar, then the speaker name in bold with a tabular ink-3 timestamp above the comment text. On framed pages the kind pill sits top right and drops under the text below 560px; in the room's side panel it always sits under the text, with the text at body-small. A speaker Critbot is unsure of shows an empty-ring avatar, an ink-2 name and a sunk attribution well of name chips. In the People tab a confirmed room voice reads "Dana Wu, confirmed" with an Undo text button that returns it to the guess. In the room the speaker name on every comment is a quiet button (underlined on hover): it opens a "Who said this?" well of name chips under the comment to reassign that one comment, plus Undo for a confirmed room voice. In the room the transcript runs newest first, with the words being spoken now in ink-3 above the newest comment; each older comment steps down in opacity (to a 45% floor) and colour saturation, and returns to full strength on hover, focus, selection or edit. The crit record in Team crits stays chronological.

### Avatar
Initials (two letters, 11px bold) in a 28px circle, tinted with a kind pair chosen by speaker index; in the sample crit's People tab a photo fills the circle. Decorative (`aria-hidden`); the name beside it carries identity.

### Scorecard mark
An 18px circle. Met is filled approval green with a white check; unmet is an empty ring in Control Line with the label dropped to weight 500 in ink-2.

### Figma plugin
The plugin inlines the same tokens under its own names (paper, rule, hover) because it must be one file, follows Figma's theme via `html.figma-dark`, and runs a step smaller: 12px body, 11px meta, 26px buttons, 18px title. Its item queue is hairline rows with the same kind pills.

## Do's and Don'ts

### Do:
- **Do** put every work area on a framed page in a white panel (10px radius, 1px hairline) on the grey ground, headed by a bold Section-size label.
- **Do** divide content inside a surface with 1px hairline rows and sunk-grey hover.
- **Do** use 6px corners for controls and full pills for status, kind, count and recording labels.
- **Do** print the kind word inside every kind pill and keep a name beside every avatar.
- **Do** use tabular numerals for times, counts and scores.
- **Do** keep dark mode on the OS setting through the same custom properties, with `data-theme` as the override.
- **Do** use the 2px suggestion-blue outline for keyboard focus.
- **Do** keep the crit room's top bar to wordmark, title, state and timer, and its recording control centred in the bottom bar.
- **Do** keep Critbot's live read small on the stage (a pill of lights, a condensed card on demand) and give the stage to the design.
- **Do** label anything in the sample crit as sample or generated.

### Don't:
- **Don't** use red for anything except recording state.
- **Don't** strip panels back to bare hairline rules on white; that is the rejected ledger version.
- **Don't** add drop shadows to panels, bars or the side panel; shadows are only for what floats over the stage.
- **Don't** add a second typeface or uppercase tracked labels; hierarchy is weight and size in one grotesk.
- **Don't** nest panels inside panels; use a sunk well or hairline rows.
- **Don't** let a tint carry meaning without its word.
- **Don't** put navigation or settings in the crit room; the wordmark goes home.
