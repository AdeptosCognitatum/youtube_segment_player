# Prompt for the Phase 4 Codex Session

Continue development of the YouTube Segment Player from the current workspace.

Before changing anything, read completely:

1. `README.md`
2. `YOUTUBE_SEGMENT_PLAYER_DESIGN.md`
3. `YOUTUBE_SEGMENT_PLAYER_CODEX_HANDOFF.md`
4. `YOUTUBE_SEGMENT_PLAYER_PHASE3_HANDOFF.md`
5. `YOUTUBE_SEGMENT_PLAYER_PHASE4_HANDOFF.md`
6. `CONFIGURATION_JSON_SCHEMAS.md`
7. `DEFENSIVE_INPUT_PARAMETER_VALIDATION.md`
8. `public/index.html`

Phase 3 is complete. Implement Phase 4 only: deploy the existing application to the web using Cloudflare Pages with Git integration.

Requirements:

- Preserve the current runtime behavior and UI.
- Publish only the `public/` directory.
- Keep documentation and other repository artifacts outside the deployed asset directory.
- Use the production branch, expected to be `main`, for production deployment.
- Use a development or feature branch for preview testing before production.
- Do not add a backend, Workers API, database, authentication, analytics, advertisements, API key, video downloading, or re-encoding.
- Keep local development bound to loopback:

  ```bash
  python3 -m http.server 8080 --bind 127.0.0.1 --directory public
  ```

- Open the local browser page exactly at `http://localhost:8080/index.html`.
- Verify the deployed HTTPS origin with a confirmed embeddable finite YouTube video.
- Verify `origin: window.location.origin` remains intact.
- Verify configuration URLs, JSON save/load, playlist save/load, playlist playback, seeking, Loop, Autoplay, and responsive layout on the deployed origin.
- Record actual deployment and browser test results separately from proposed tests.
- Check that root-level Markdown files are not publicly served by the deployed site.
- Do not proceed beyond the Phase 4 acceptance gate without explicit approval.

Before implementation, inspect the repository and provide a concise deployment plan covering Cloudflare project settings, branch behavior, public-directory boundary, domain choice, cost assumptions, and the test plan. Wait for approval before making deployment-related changes or external Cloudflare mutations.

At handoff, report the deployed URL, branch and deployment configuration, tests performed, known limitations, and any user actions still required.
