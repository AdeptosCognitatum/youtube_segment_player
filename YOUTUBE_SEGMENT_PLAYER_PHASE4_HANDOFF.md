# YouTube Segment Player — Phase 4 Handoff

## Phase boundary

Phase 3 is complete. Phase 4 is deployment to the public web using Cloudflare.

Do not begin additional product features, backend storage, authentication, advertisements, or account synchronization during the initial deployment work. Stop at the Phase 4 acceptance gate and wait for explicit approval before expanding scope.

## Current application state

The runtime is a single human-readable `public/index.html` containing inline CSS and vanilla JavaScript. It has no backend, build tooling, database, API key, video downloading, video re-encoding, or third-party runtime dependency beyond the YouTube IFrame Player API.

Implemented functionality includes:

- YouTube URL or ID input.
- Start and End fields displayed as `HH:MM:SS` timecodes.
- Full-video dual-handle segment selection timeline.
- Fade-in, fade-out, and volume controls.
- Draggable audio envelope.
- Play, Pause, Replay, Loop, and optional Autoplay.
- Segment-relative playback scrubber with click, drag, and keyboard seeking.
- Light/dark theme control.
- URL query-parameter configuration.
- Configuration URL display and copy control.
- Defensive validation for untrusted configuration input.
- Single-configuration JSON save/load.
- Playlist creation from the current configuration only.
- Playlist naming, item display, add/use/remove controls, drag-and-drop ordering, and inline remove confirmation.
- Playlist sequential playback.
- Playlist JSON save/load with a 20-item limit.
- Playlist title metadata lookup when available.
- Translucent playlist scroll indicators.

Shuffle mode is intentionally out of scope. Blank playlist creation is intentionally out of scope; playlists begin from the current valid configuration.

## Repository layout

The application was moved to `public/index.html`. Documentation and project artifacts remain outside the public directory.

Target deployment shape:

```text
youtube-segment-player/
├── .gitignore
├── README.md
├── YOUTUBE_SEGMENT_PLAYER_DESIGN.md
├── YOUTUBE_SEGMENT_PLAYER_CODEX_HANDOFF.md
├── YOUTUBE_SEGMENT_PLAYER_PHASE3_HANDOFF.md
├── YOUTUBE_SEGMENT_PLAYER_PHASE4_HANDOFF.md
├── CONFIGURATION_JSON_SCHEMAS.md
├── DEFENSIVE_INPUT_PARAMETER_VALIDATION.md
├── skills/
└── public/
    └── index.html
```

Only the `public/` directory should be published. Root-level Markdown files must not be included in the deployed asset directory.

## Chosen deployment direction

The preferred first deployment is Cloudflare Pages with Git integration:

- Connect the GitHub repository to a Cloudflare Pages project.
- Configure `main` as the production branch.
- Configure `public` as the output directory.
- Use no build command unless Cloudflare requires an explicit no-op configuration.
- Use a development branch for testing and preview deployments.
- Merge or squash reviewed work into `main` to deploy production.

Cloudflare Pages is being chosen because the current application is static and low traffic. Do not introduce Workers, Pages Functions, a database, or authentication during this phase.

Cloudflare’s current documentation indicates that static asset requests are free and unlimited on Pages. The Free plan currently lists limits including 500 builds per month, 20,000 files per site, and a 25 MiB maximum asset size. Verify current limits in the Cloudflare dashboard and official documentation before making cost claims.

The free `*.pages.dev` address is sufficient for the first acceptance test. A custom domain may be added later; domain registration is a separate possible cost from Cloudflare static hosting.

## Branch and deployment workflow

Recommended workflow:

```text
development or feature branch
    → local validation
    → Cloudflare preview deployment
    → review and manual testing
    → merge/squash into main
    → production deployment
```

Preview URLs may be publicly reachable. Do not commit secrets or private content. A private GitHub repository is compatible with a public deployed site.

## Deployment concerns

### Public origin

The browser origin will change from `http://localhost:8080` to the Cloudflare HTTPS origin. The application already passes `origin: window.location.origin` to the YouTube player. Verify that the selected acceptance videos permit embedding from the deployed public origin.

### Local development command

The current local command must serve the moved public directory:

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Open exactly:

```text
http://localhost:8080/index.html
```

Do not substitute `127.0.0.1` in the browser URL.

### Static asset boundary

Verify that deployed URLs cannot retrieve repository Markdown files simply by guessing paths. Only files under `public/` should be part of the Pages output. The Git repository may contain documentation without making that documentation public.

### Configuration URLs

Configuration URLs use the deployed page origin and query parameters. Test that copied URLs round-trip on the Cloudflare deployment, including video ID, Start and End, fades, volume, Loop, and Autoplay.

### Browser and YouTube behavior

Test at least one confirmed embeddable finite video. Record actual results for initial page load, manual video loading, autoplay, segment playback, endpoint stopping, looping, seeking, playlist playback across same-video and different-video items, JSON save/load, playlist save/load, theme switching, and responsive layouts.

Do not claim successful YouTube playback solely because the HTML deployment succeeded. YouTube embedding errors remain external policy behavior.

## Security and privacy boundaries

- Keep the application client-only during initial deployment.
- Do not add a backend or expose a LAN-accessible server.
- Do not add API keys.
- Treat URL parameters and JSON files as untrusted data.
- Preserve atomic validation and no-code-execution behavior.
- Do not expose root documentation through the public asset directory.
- Do not add analytics, advertisements, or tracking without explicit approval.

## Future expansion, not Phase 4

Potential later work includes localStorage named configuration libraries, browser persistence, authenticated synchronization, Workers or Pages Functions, database-backed configuration storage, and cost-offsetting mechanisms. These are not required for the first deployment and should not be introduced implicitly.

## Acceptance gate

Phase 4 is complete when:

- The application is deployed from the intended Git branch to a public Cloudflare Pages URL.
- Only `public/index.html` is published as the application asset.
- The deployed page loads over HTTPS.
- YouTube playback works from the deployed origin for a confirmed embeddable video.
- Configuration URLs round-trip on the deployed origin.
- Single-configuration JSON save/load works.
- Playlist creation, ordering, playback, and playlist JSON save/load work after deployment.
- The exact local development command remains documented and functional.
- Actual tests, limitations, and Cloudflare plan assumptions are recorded.

Stop at this gate and request approval before adding backend services or further product features.
