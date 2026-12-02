# YouTube Segment Player

A local-first browser player for playing a selected segment of an existing YouTube video, with configurable audio fades.

## Why this exists

YouTube provides the video stream, but its normal player does not provide a simple, portable way to play only a chosen interval with a fade-out. This project supplies a small player for that purpose without downloading, re-encoding, or redistributing video content.

The project is intentionally local-first. The application files can be shared as a folder or ZIP, while YouTube remains responsible for delivering the video. Internet access is therefore required for the YouTube API and stream.

## How it works

- The runtime is a single `index.html` file with inline CSS and vanilla JavaScript.
- It uses the official YouTube IFrame Player API.
- The application monitors the video's actual `getCurrentTime()` position with a 50 ms timer.
- Fade volume is calculated from video position rather than wall-clock time.
- Playback stops at the configured endpoint by pausing the player and setting volume to zero.
- Replay is explicit; looping is not currently implemented.
- No backend, database, build tooling, API key, video download, or third-party runtime dependency is used.

## Current status: Phase 2 implementation

Implemented controls:

- YouTube URL or 11-character video ID
- Segment start time
- Segment end time
- Fade-out duration
- Play and Replay
- Pause, loop, and optional autoplay
- Shared dual-handle video timeline
- Numeric and draggable fade-in/fade-out controls
- Draggable plateau-volume control
- Basic validation and status/error reporting

The acceptance video used so far is:

`https://youtu.be/GHDVErAq19A?is=GpcHMaD5QDOoq8iX`

### Important playback limitation

Directly opening the file with `file://` resulted in YouTube Error 153 (video player configuration error). This is expected for this setup: YouTube may not receive a usable web origin/referrer from a local file.

Opening the same application through a loopback HTTP server worked:

`http://localhost:8080/index.html`

The local server must bind exclusively to `127.0.0.1`. The application does not require LAN access or LAN discovery.

## Running locally

From the project directory, use Python's static server with an explicit loopback bind:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open:

<http://127.0.0.1:8080/index.html>

Stop the server with `Ctrl-C`.

On Windows, the equivalent command is usually:

```bat
py -m http.server 8080 --bind 127.0.0.1
```

The project can be shared as a folder or ZIP, but a recipient needs either Python or another local static HTTP server. The application is not currently a self-contained executable.

## Phase 1 verification

Confirmed manually:

- `file://` launch: YouTube Error 153.
- Localhost HTTP launch: embed loaded and playback worked.

The Phase 2 behavior is implemented but still requires manual acceptance testing across browsers:

- Start and end enforcement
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

Timing and volume updates are best effort. The player does not claim frame-accurate stopping or frame-synchronous volume changes.

## Project boundaries

The current work stops at Phase 2. Later phases may add URL configuration, JSON import/export, and configured HTML export. Those features are not implemented yet.

