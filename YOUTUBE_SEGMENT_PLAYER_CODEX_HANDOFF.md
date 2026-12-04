# YouTube Segment Player — Codex handoff

## Goal and working agreement

Build a local-first, portable, single-file browser application for playing a selected portion of an existing YouTube video with configurable audio fades. Unlike [ClipBack](https://clipback.tv/), playback must stop by default rather than loop. The user has approved the requirements below, including both draggable controls and all three configuration distribution mechanisms.

**Start with Phase 1 only.** Inspect the workspace, read this entire specification, identify technical concerns, and propose a short implementation plan. Wait for user approval before coding. Stop at each phase boundary for manual acceptance and explicit approval. Keep token expenditure and changes small; do not build polished UI or speculative infrastructure before feasibility is demonstrated. Do not overwrite unrelated files. Distinguish actual test results from proposed tests.

## Architecture and portability

- One self-contained `index.html` with inline CSS and vanilla JavaScript; no build tooling, backend, database, API key, video downloading, re-encoding, or third-party runtime dependencies beyond YouTube itself.
- Use the official [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) and [player parameters](https://developers.google.com/youtube/player_parameters).
- All application logic runs in the browser. Internet access remains necessary for YouTube's API and video stream. Preserve native player controls, branding, and embedding restrictions; do not bypass security or autoplay policies.
- **First experiment:** open the HTML directly via `file://` and attempt playback of a known embeddable video. Record browser, outcome and error codes (especially Error 153, missing referrer/client identification). Direct double-click execution is a desired distribution property, not a guaranteed capability.
- Compare against local HTTP:
  - `python3 -m http.server 8080 --bind 127.0.0.1 --directory public`
  - Then open exactly `http://localhost:8080/index.html`.
  - The server binds to loopback, while the browser hostname must be `localhost` because the working YouTube origin is passed to the player. No public hosting is required for this fallback. If direct file playback fails, report it to the user before proceeding; do not silently redefine the attachment portability requirement. Public static hosting is optional, not required.

## Canonical configuration

Use one validated configuration object for UI, playback, query parameters, JSON and HTML exports. Times are seconds (fractional values allowed); start/end are absolute positions on the original video timeline; fades are durations. UI supports 1 ms resolution, but actual seeking, stopping and audio updates are best effort, limited by keyframes, frame rate, API latency and browser scheduling. Do not claim frame-accurate playback or frame-synchronous volume updates.

| Field / query key | Default | Meaning |
|---|---|---|
| `v` | unset | YouTube video ID; UI also accepts watch, short and embed URLs |
| `start` | 0 | Segment start |
| `end` | video duration | Segment end |
| `fadein` | 0 | Fade-in duration |
| `fadeout` | 0 | Fade-out duration |
| `volume` | 100 | Normal playback volume, integer 0–100 |
| `loop` | 0 | Repeat only when explicitly enabled |
| `autoplay` | 0 | Attempt autoplay only when enabled, subject to browser policy |

Validate finite nonnegative times, start < end, end <= video duration once known, valid video ID, booleans and volume. Reject overlapping fades (sum greater than segment length) initially; this is a proposed engineering default. Do not silently change explicit invalid values. For dragging, constrain handles to valid ranges. An omitted end resolves to the actual duration when available. Use a finite-duration prerecorded video for the prototype; live streams are out of scope initially.

## Phase 1 — Technical feasibility (minimal UI)

1. Create a tiny page with the IFrame API and test `file://` versus localhost as above. Report results before investing further.
2. Add plain inputs for YouTube URL/ID, start, end and fade-out duration, plus Play/Replay and status/error text. No custom timeline, envelope, elaborate CSS or export functionality yet.
3. Load/cue the video at the requested start after API readiness; use user-initiated playback. Wait for duration metadata as necessary.
4. Monitor actual `getCurrentTime()` during playback. Start with a single 50 ms polling interval (adjust empirically; no real-time guarantee). Recompute volume from video position, not wall-clock time.
5. At the endpoint, set volume to zero if fading, pause, stop monitoring and enter a completed state. Do not loop or auto-restart. Replay explicitly resets state, restores appropriate starting volume, seeks to start and plays again.
6. Verify manual pause/resume, buffering, native ENDED event, seeking and replay. Report actual timing/volume behavior and any limitations. Consider `endSeconds` as an additional guard only after testing its interaction with seeks/replay.

### Playback and audio logic

For segment start S, end E, current position t, fade-in duration I, fade-out duration F, and normal volume V:

```text
in_gain  = I > 0 ? clamp((t - S) / I, 0, 1) : 1
out_gain = F > 0 ? clamp((E - t) / F, 0, 1) : 1
volume   = round(V * min(in_gain, out_gain))
```

Phase 1 uses I=0 and V=100. Linear gain in the API's volume units is the initial default, not a perceptual loudness guarantee. Avoid redundant volume writes. Pauses/buffering must not advance fades independently of video position. Recompute after seeks. Use a single timer and guard asynchronous callbacks against stale video/playback state; clean up on pause, completion, error or video replacement. Prevent native controls from silently allowing unbounded playback outside the configured segment; test a consistent policy (proposed: seek back to start if below start, stop if at/beyond end). Native controls and asynchronous seeking can introduce transient deviations; report them rather than claiming strict enforcement. Handle natural video end, unavailable/private videos, embedding disabled, API load errors and blocked autoplay. Test desktop first; mobile volume support is uncertain.

**Gate:** user manually confirms feasibility and acceptable start/stop/fade/replay behavior, and explicitly accepts any portability limitation, before Phase 2.

## Phase 2 — Functional application and approved UI

Keep a compact single-page layout: YouTube URL input, native embedded video, video segment timeline, audio envelope, numeric fields, Play/Pause/Replay controls, loop and autoplay toggles, and status/errors. No reliance on color alone.

### Video timeline — mandatory true dual-handle range slider

- One shared horizontal track representing the full video duration, with independently draggable start and end handles and a highlighted selected interval. Two separate sliders are NOT an acceptable substitute.
- Display precise start/end fields in `MM:SS.mmm` or `HH:MM:SS.mmm`; accept seconds as well. Display selected duration.
- Bidirectional synchronization: dragging updates fields; editing valid fields repositions handles. Allow normal intermediate text editing before validation/commit. Support keyboard operation and accessible labels.
- Constrain start/end ordering and bounds; update timeline scale when video duration changes. A playhead is useful but optional.

### Audio envelope — mandatory draggable dual-handle control

- Separate graph whose horizontal axis spans only the selected segment, and vertical axis spans 0–100% volume.
- Show a piecewise-linear envelope: rise from zero to normal volume over fade-in (if enabled), plateau, then fall to zero over fade-out (if enabled). Zero-duration fades mean no ramp at that edge.
- Two independently horizontally draggable handles: end of fade-in at S+I and beginning of fade-out at E-F. These form a dual-handle range control on the same envelope, not separate sliders. Dragging them changes fade durations. Provide a vertically draggable volume handle on the plateau to adjust normal volume. Handle coincident points/zero-duration fades without making handles inaccessible.
- Numeric fade-in and fade-out duration fields with 1 ms resolution and a volume field with 1% resolution. Synchronize both directions with the graph. Provide keyboard-accessible alternatives. Use SVG or native DOM/pointer events without third-party libraries.
- Keep fades within segment duration and prevent overlap. If a segment edit makes existing fades invalid, surface the conflict and require correction before playback (proposed default); do not silently alter values. Rescale graph when segment changes.

### Behavior

Add fade-in, configurable volume, optional looping and autoplay. Looping restores the correct starting envelope volume and restarts at S; default remains single-play. On replay, reset state even after natural end. Handle configuration changes predictably (proposed: commit changes while paused or stop playback before applying). Preserve native player controls and provide clear feedback when autoplay is blocked.

**Gate:** user verifies both actual draggable dual-handle controls, vertical volume control, precise field synchronization, validation and playback behavior before Phase 3.

## Phase 3 — Configuration exchange and polish

All three mechanisms are approved. Implement using the same canonical configuration and validation logic; no separate playback implementations.

### 1. URL parameters

Example (parameters belong to OUR player, not YouTube's watch URL):

```text
http://localhost:8080/index.html?v=VIDEO_ID&start=10.250&end=112.500&fadein=2&fadeout=5&volume=80&loop=0&autoplay=0
```

Parse parameters on page load, populate controls, and configure playback. Provide **Copy Configured URL** using `URL` / `URLSearchParams`. A `file://` URL can also carry parameters if direct playback works. Localhost and filesystem URLs are not universally shareable: recipient must already have the player at an appropriate location. Do not imply the link alone contains the application. Clipboard access may require a fallback selectable text field.

### 2. JSON import/export

Export a small JSON file containing the canonical settings (proposed: include a schema version). Import via file picker, validate before applying, and restore controls and playback settings. JSON contains no application code; recipient needs a copy of the player. Treat imported data as untrusted; never execute it as code.

### 3. Export configured HTML

Provide **Export HTML** to download a standalone copy of the complete player with the current validated settings embedded. Recipient should not need to enter settings manually or install application dependencies. Keep controls functional/editable. No original video bytes included. Direct double-click playback depends on Phase 1 findings; otherwise recipient needs a local static HTTP server or optional static hosting. Document this limitation clearly. Export from a clean application template rather than serializing the live iframe/runtime DOM. Safely encode embedded configuration; avoid script injection. Test re-export from an exported copy.

Proposed precedence: defaults < embedded HTML configuration < explicit URL parameters; JSON import replaces current settings only after validation. Export effective settings, not stale query values. Use one schema across all formats. Keep polish modest and avoid extra features unless requested.

## Acceptance tests

Use a known embeddable video longer than 112.5 seconds. The original example was approximately 0:10–1:52; https://clipback.tv/clip/_c48Syoa is reference only, not a YouTube ID. Ask the user for the original YouTube URL if needed.

| Phase | Test | Expected result |
|---|---|---|
| 1 | Direct file vs localhost | Record actual playback outcome and error codes for each |
| 1 | Start 10, end 112, fade-out 5 | Start near 10; normal volume until 107; fade toward zero; stop near 112; no loop |
| 1 | Fade-out 0 | Stop without intentional volume ramp |
| 1 | Replay after completion | Restart at segment start with correct volume |
| 1 | Pause/buffer during fade | Fade follows video position, not wall clock |
| 1 | Seek within/outside segment | Recompute gain; apply documented boundary policy |
| 1 | Invalid bounds / omitted end / natural end | Clear errors or correct duration resolution and completion |
| 2 | Drag both video handles; edit fields | Shared range track and numeric fields stay synchronized |
| 2 | Drag both fade handles and volume handle | Envelope and fields update in both directions |
| 2 | Zero fades, overlapping fades, short segment | Correct shape or clear validation; no inaccessible handles |
| 2 | Loop on/off; replay; autoplay blocked | Correct repeat behavior and manual playback fallback |
| 3 | Copy configured URL and reopen | Restore all settings at a valid player location |
| 3 | JSON export/import round trip | Restore settings; reject malformed input safely |
| 3 | Export HTML, open in fresh browser context | Complete player and settings present; verify supported launch mode |
| 3 | Re-export configured HTML | Fresh copy retains updated settings and functional controls |

## Deliverables and unresolved decisions

Keep `index.html` as the runtime deliverable. Add a short README with launch instructions, tests actually performed, supported browsers, and limitations once the prototype is working. The 50 ms polling interval, linear volume curve, overlap rejection, boundary policy and configuration precedence are proposed defaults, adjustable after testing. Direct file playback, actual timing accuracy, smoothness of volume updates, mobile behavior and exported HTML portability require empirical verification. Do not claim success without testing. Do not proceed beyond the current approved phase.
