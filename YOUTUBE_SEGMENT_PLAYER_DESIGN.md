# YouTube Segment Player — Design Notes

## Purpose and constraints

The player is a local-first browser application for playing a bounded portion of an existing YouTube video with optional audio fades. It controls YouTube's embedded player; it does not download, proxy, re-encode, or redistribute video content.

The runtime is intentionally one `index.html` with inline CSS and vanilla JavaScript. There is no build step, backend, database, API key, or application runtime dependency beyond the YouTube IFrame Player API loaded from YouTube.

The page must be served from loopback HTTP for reliable embedding. Direct `file://` loading produced YouTube error 153 because the request lacked an acceptable HTTP referrer/client identity. Development instructions bind the server specifically to `127.0.0.1`, but the browser must open `http://localhost:8080/index.html`; this hostname is part of the working YouTube origin configuration. Do not substitute `127.0.0.1` in the browser URL during playback tests. Wildcard/LAN binds are not required.

## External seam: YouTube IFrame Player API

The YouTube player is the external adapter for video playback. The application depends on a small set of capabilities:

- load a video and receive readiness/state/error events;
- read current time and duration;
- seek, play, pause, and set volume.

The native YouTube controls and embedding restrictions remain visible and authoritative. The application adds best-effort segment enforcement around them; it does not claim frame-accurate seeking or frame-synchronous volume changes.

The current known-good acceptance video is `5d12mfIvBGw`. Video `GHDVErAq19A` previously worked but later returned error 150, which means embedded playback is disallowed for that video. This is a video/policy issue, not application rate limiting.

## Runtime structure

`index.html` contains three logical areas:

1. **Presentation** — semantic form controls, the native-player host, the shared video timeline, the SVG envelope, and theme styles.
2. **Configuration and validation** — extraction of YouTube IDs, numeric parsing, draft values for intermediate edits, and strict playback validation.
3. **Playback controller** — YouTube event handlers, a single 50 ms monitor, volume calculation, endpoint completion, replay, loop, and stale-run protection.

The YouTube API script is loaded dynamically after the page registers `onYouTubeIframeAPIReady`. A player is not constructed until a valid video ID exists. This supports an empty initial form without treating the absence of a video as an API failure. The player configuration passes `origin: window.location.origin`; the tested working browser origin is `http://localhost:8080`.

There are no separate playback implementations for the fields, timeline, URL/ID input, or envelope. All current controls read and write the same DOM-backed configuration values, and playback obtains a validated snapshot at Play time.

```mermaid
flowchart TD
    Browser[Browser]
    Server[Loopback static server<br/>127.0.0.1]
    App[index.html]
    UI[UI controls<br/>fields, timeline, envelope, theme]
    Draft[Draft configuration<br/>intermediate drag values]
    Validate[Validation seam<br/>canonical playback configuration]
    Controller[Playback controller<br/>state, token, 50 ms monitor]
    YouTube[YouTube IFrame Player API]
    Stream[YouTube video stream]

    Browser --> Server
    Server --> App
    App --> UI
    UI --> Draft
    Draft --> Validate
    Validate --> Controller
    Controller --> YouTube
    YouTube --> Controller
    YouTube --> Stream
```

The loopback server supplies the page; it is not an application backend. The browser owns the UI, configuration, and playback controller. YouTube remains the external playback adapter and video-stream provider.

## Configuration model

The current fields are:

| Field | Meaning | Default |
| --- | --- | --- |
| video | YouTube ID or watch/short/embed URL | unset |
| start | Absolute start position in seconds | `0` |
| end | Absolute end position in seconds | video duration after metadata loads |
| fadein | Fade-in duration in seconds | `0` |
| fadeout | Fade-out duration in seconds | `5` in the current UI |
| volume | Normal volume, 0–100 | `100` |
| loop | Restart at the segment start after completion | off |
| autoplay | Attempt playback after readiness | off |

Strict validation requires a valid video ID, finite nonnegative times, `start < end`, `end <= duration` once known, volume from 0–100, and non-overlapping fades. Explicit invalid values are reported rather than silently changed.

The `draft()` function exists because pointer dragging produces intermediate states that may be invalid while a handle is in motion. Rendering uses draft values so controls do not freeze. `config()` remains the strict seam crossed by playback and committed field validation.

## Playback state and timing

`play()` reads a validated configuration, increments a playback token, stops any prior monitor, seeks to the segment start when the current position is outside the new segment, sets the initial volume, and starts YouTube playback.

The monitor runs once every 50 ms and derives volume from `getCurrentTime()`:

```text
in_gain  = fadein  > 0 ? clamp((t - start) / fadein, 0, 1) : 1
out_gain = fadeout > 0 ? clamp((end - t) / fadeout, 0, 1) : 1
volume   = round(normal_volume * min(in_gain, out_gain))
```

Volume writes are skipped when the rounded value has not changed. At or beyond the endpoint, the player is muted and paused. Looping explicitly seeks back to `start`, restores the starting envelope volume, and starts a new monitor cycle. Otherwise the player enters a completed state.

Pause, buffering, completion, errors, and video replacement stop the interval. The token prevents an older callback from affecting a newer playback run.

When a video is replaced, the old duration is cleared, End is reset to an omitted draft, and fresh metadata is polled until available. An out-of-range Start is reset to zero; then End and the timeline are redrawn against the new duration.

## Interactive controls

### Video timeline

The timeline is one shared track with two independent handles. The selected region is rendered between them. Start and end text fields are bidirectionally connected to the handles. The drag code maintains a small positive gap so the handles cannot become permanently coincident.

### Audio envelope

The envelope's horizontal axis represents only the selected segment and its vertical axis represents normal volume from 0% to 100%.

- Fade-in is a left-pointing triangle. Its vertical edge identifies the end of the fade-in and it moves horizontally from the segment start toward the fade-out boundary.
- Fade-out is a right-pointing triangle. Its vertical edge identifies the start of the fade-out and it moves horizontally from the fade-in boundary toward the segment end.
- The speaker handle moves vertically. Up increases volume; down decreases it. Its center is clamped so the icon remains above the 0% baseline and within the graph.

The numeric fade and volume fields remain the keyboard-accessible alternatives to pointer dragging. If an edit creates overlap, the graph continues to render the draft while playback reports the validation error.

## Themes

Dark mode is the default. Theme colors are CSS custom properties on `:root`; a `data-theme="light"` attribute switches to the light palette. The checkbox preference is stored in `localStorage`. Theme state does not affect playback configuration.

## Portability and security

The distributable application is the HTML file plus a local static-server launcher/instructions. A URL alone cannot share the application because the recipient still needs the player files at a valid HTTP location. A future configured-HTML export must embed settings safely and must not serialize the live iframe/runtime DOM.

Only YouTube and the local loopback server are in scope. Do not introduce LAN discovery, wildcard server binds, video downloading, proxying, or code execution from imported configuration.

## Phase 3 seam

The URL-configuration portion of Phase 3 is implemented through the existing validation seam. URL parameters are applied on page load, and the Configured URL control serializes the effective current settings. Clipboard failure falls back to selecting the URL for manual copying.

The remaining Phase 3 work should introduce one canonical configuration representation behind the existing validation seam, then adapt it to:

- JSON import/export;
- configured HTML export.

The URL adapter must not create parallel playback logic, and future adapters must follow the same rule. Exported settings must be the effective validated settings, not stale query values. Defaults, embedded configuration, and explicit URL parameters should follow the precedence specified in the project handoff.

