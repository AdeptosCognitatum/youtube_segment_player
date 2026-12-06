# YouTube Segment Player

A local-first browser player for playing a selected segment of an existing YouTube video, with configurable audio fades.

Now deployed to the Web via Cloudflare at:
- https://youtube-segment-player-ad5.pages.dev/

## Why this exists

YouTube provides the video stream, but its normal player does not provide a simple, portable way to play only a chosen interval with a fade-out. This project supplies a small player for that purpose without downloading, re-encoding, or redistributing video content.

The project is intentionally local-first. The application files can be shared as a folder or ZIP, while YouTube remains responsible for delivering the video. Internet access is therefore required for the YouTube API and stream.

## How it works

- The runtime is a single `index.html` file with inline CSS and vanilla JavaScript.
- It uses the official YouTube IFrame Player API.
- The application monitors the video's actual `getCurrentTime()` position with a 50 ms timer.
- Fade volume is calculated from video position rather than wall-clock time, using fade-in, fade-out, and normal-volume settings.
- Playback stops at the configured endpoint by pausing the player and setting volume to zero.
- Replay is explicit; looping is opt-in.
- The UI includes a dual-handle segment timeline and a draggable audio envelope.
- No backend, database, build tooling, API key, video download, or third-party runtime dependency is used.

## Current status: Phase 3 URL configuration implemented

Implemented controls:

- YouTube URL or 11-character video ID
- Segment start time
- Segment end time
- Fade-in and fade-out durations
- Play and Replay
- Pause, loop, and optional autoplay
- Shared dual-handle video timeline
- Numeric and draggable fade-in/fade-out controls
- Draggable plateau-volume control
- Basic validation and status/error reporting
- Light and dark themes, defaulting to dark mode, with saved preference
- Empty initial video state; the player is created after a valid video is entered
- URL query-parameter configuration for video, segment, fades, volume, loop, and autoplay
- Configured URL display and copy, with selectable-text fallback when clipboard access fails

JSON import/export and playlist JSON save/load are implemented. Configured standalone HTML export remains to be implemented.

### Planned JSON formats

JSON configuration files will use a versioned envelope with `format`, `version`, and `type` fields. Version 1 supports one canonical configuration per file; a future `playlist` type is reserved for ordered collections of up to 20 configurations. See [CONFIGURATION_JSON_SCHEMAS.md](CONFIGURATION_JSON_SCHEMAS.md) for the detailed schemas, validation rules, and future playlist decisions.

The current acceptance video is:

`https://www.youtube.com/watch?v=5d12mfIvBGw`

The earlier test video became unavailable for embedded playback and returned YouTube error 150. Error 150 indicates that the video owner or YouTube policy does not allow embedding; it is not an application rate-limit error.

### Important playback limitation

Directly opening the file with `file://` resulted in YouTube Error 153 (video player configuration error). This is expected for this setup: YouTube may not receive a usable web origin/referrer from a local file.

Opening the same application through a loopback HTTP server worked:

`http://localhost:8080/index.html`

The local server must bind exclusively to `127.0.0.1`, but the browser must open the page using the hostname `localhost`. The player passes `window.location.origin` to YouTube, and the tested working origin is `http://localhost:8080`. Do not substitute `http://127.0.0.1:8080` for the browser URL during playback tests. The application does not require LAN access or LAN discovery.

## Running locally

From the project directory, use Python's static server with an explicit loopback bind:

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Then open:

<http://localhost:8080/index.html>

Stop the server with `Ctrl-C`.

On Windows, the equivalent command is usually:

```bat
py -m http.server 8080 --bind 127.0.0.1 --directory public
```

The project can be shared as a folder or ZIP, but a recipient needs either Python or another local static HTTP server. The application is not currently a self-contained executable.

## Phase 1 verification

Confirmed manually:

- `file://` launch: YouTube Error 153.
- Localhost HTTP launch: embed loaded and playback worked.

Phase 2 behavior is implemented and has been manually exercised during development. Broader browser acceptance testing remains useful for:

- Start and end enforcement
- Default start is `0` seconds; a blank end resolves to the video's duration after metadata loads.
- Fade-out timing
- Pause and resume
- Buffering
- Seeking within or outside the segment
- Replay after completion
- Natural YouTube video end
- Invalid bounds and unavailable videos
- Timeline and envelope drag/field synchronization
- Overlapping fades and zero-duration fades
- Looping and blocked autoplay feedback
- Light/dark theme switching

Timing and volume updates are best effort. The player does not claim frame-accurate stopping or frame-synchronous volume changes.

## Phase 2 design decisions

- The end field starts blank and is populated with the loaded video's duration once metadata is available.
- Fades are rejected when their combined duration exceeds the segment length.
- Timeline and envelope dragging remains visually responsive during intermediate edits; strict validation occurs before playback and after committed field edits.
- Fade handles are bottom-anchored directional triangles. Their ranges prevent overlap.
- The volume handle is a vertically draggable speaker icon constrained to the envelope's 0–100% range.
- Configuration changes stop active playback so the next Play action uses the new validated configuration.
- A small playback token and one interval prevent stale timer callbacks from controlling a replaced or completed playback run.
- YouTube receives `window.location.origin`; for the tested setup, the server binds to `127.0.0.1` but the page must be opened at `http://localhost:8080/index.html`.
- Replacing the video waits for fresh duration metadata and resets out-of-range segment values before redrawing the timeline.

## Project boundaries

The current work includes the URL-configuration portion of Phase 3. JSON import/export and configured HTML export remain pending. See [YOUTUBE_SEGMENT_PLAYER_PHASE3_HANDOFF.md](YOUTUBE_SEGMENT_PLAYER_PHASE3_HANDOFF.md) before continuing.

