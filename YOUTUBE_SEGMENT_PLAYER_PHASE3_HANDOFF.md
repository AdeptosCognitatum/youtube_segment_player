# YouTube Segment Player — Phase 3 Handoff

## Working agreement

Continue from the completed Phase 2 implementation. Implement Phase 3 only, stop at its acceptance gate, and wait for explicit user approval before unrelated polish or further features. Keep the single-file runtime, inline CSS/JavaScript, vanilla browser APIs, and local-first distribution model.

Read these files before changing code:

- [README.md](README.md)
- [YOUTUBE_SEGMENT_PLAYER_DESIGN.md](YOUTUBE_SEGMENT_PLAYER_DESIGN.md)
- [YOUTUBE_SEGMENT_PLAYER_CODEX_HANDOFF.md](YOUTUBE_SEGMENT_PLAYER_CODEX_HANDOFF.md)
- [index.html](public/index.html)

## Current implementation state

Phase 2 is complete in `index.html`:

- YouTube IFrame Player API integration
- loopback HTTP requirement: bind the server to `127.0.0.1`, then open `http://localhost:8080/index.html`; do not use `127.0.0.1` as the browser hostname
- URL or ID input
- start/end fields and shared dual-handle video timeline
- fade-in, fade-out, and volume fields
- draggable envelope with bottom directional fade triangles and a speaker volume handle
- strict playback validation with draft-tolerant rendering
- 50 ms position-based volume monitoring
- Play, Pause, Replay, loop, and autoplay controls
- light/dark theme toggle, dark by default, persisted locally
- status and YouTube error reporting
- empty initial video field; the player is created only after a valid ID/URL is entered
- dynamic API bootstrap with `onYouTubeIframeAPIReady` registered before the API script loads
- YouTube `origin` set from `window.location.origin`; use `http://localhost:8080`, not `http://127.0.0.1:8080`, in the browser
- video replacement waits for fresh duration metadata and repairs out-of-range Start/End values
- URL query parameters populate the video, segment, fade, volume, loop, and autoplay controls on page load
- Configured URL display and copy are implemented, with selectable-text fallback when clipboard access fails

JSON import/export and configured HTML export are not yet implemented.

The recommended acceptance video is `5d12mfIvBGw`; no video is loaded by default. The former video `GHDVErAq19A` returned error 150 because embedded playback was disallowed on the tested origin. Direct `file://` playback returned error 153; localhost playback worked.

Do not regress the current formatting: `index.html` is intentionally human-readable with normal whitespace and indentation.

## Phase 3 scope

Add configuration exchange using the same canonical validated settings:

1. URL query parameters
2. JSON import/export
3. Configured HTML export

Do not add a backend, public hosting, video download, re-encoding, third-party runtime dependency, or LAN-accessible server.

## Recommended implementation order

1. Extract the current DOM-backed settings into one canonical configuration object and validation path without changing playback behavior.
2. Add URL parsing on page load using `URL`/`URLSearchParams`.
3. Add **Copy Configured URL**, with a selectable-text fallback if clipboard access is unavailable.
4. Add JSON export and import. Include a small schema version if useful; validate imported data before applying it and never execute imported content.
5. Add configured HTML export from a clean template/source representation, not the live iframe/runtime DOM. Safely encode embedded settings.
6. Verify re-opening exported HTML and re-exporting from an exported copy.
7. Update README with actual tests, supported launch mode, and limitations.

## Configuration contract

Use these names and meanings:

| Setting | Query key | Meaning |
| --- | --- | --- |
| video ID | `v` | 11-character YouTube ID |
| start | `start` | absolute seconds, default `0` |
| end | `end` | absolute seconds, default video duration |
| fade-in | `fadein` | duration seconds, default `0` |
| fade-out | `fadeout` | duration seconds |
| volume | `volume` | integer 0–100 |
| loop | `loop` | `0` or `1`, default `0` |
| autoplay | `autoplay` | `0` or `1`, default `0` |

Precedence should be:

```text
defaults < embedded HTML configuration < explicit URL parameters
```

JSON import replaces current settings only after validation. Export the effective current settings, not stale query values. An omitted end may be represented until duration is known, then resolved to the actual duration.

## Acceptance checklist

- URL parameters populate every control and restore playback settings.
- Copy Configured URL round-trips at a valid localhost player location.
- Clipboard failure has a usable fallback.
- JSON export/import round-trips settings.
- Malformed or invalid JSON is rejected without changing the current configuration.
- Exported HTML opens with settings already populated and controls remain editable.
- Exported HTML does not include original video bytes.
- Re-exporting from an exported copy retains the updated settings and remains functional.
- Documentation clearly states that the recipient needs the player files and a supported HTTP launch mode; a URL alone does not host the application.
- `file://` limitations remain documented rather than hidden.

## Verification discipline

Distinguish actual browser tests from proposed tests. Test with the known-good video or another confirmed embeddable finite video. Use only loopback server commands such as:

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Open the page specifically at `http://localhost:8080/index.html`. The exact `localhost` origin is passed to YouTube and was required for the tested video to avoid Error 150.

Before handoff, run JavaScript syntax validation and `git diff --check`, then report what was and was not manually verified. Do not proceed beyond Phase 3 without explicit user approval.

