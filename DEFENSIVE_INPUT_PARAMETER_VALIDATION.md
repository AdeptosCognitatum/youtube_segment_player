# Defensive Input and Parameter Validation

## Purpose

All configuration supplied through URL parameters, JSON files, future embedded HTML configuration, and UI controls must be treated as untrusted input.

The application is currently a client-only static application with no backend. The primary risks are invalid playback state, excessive parsing work, and browser-side code injection. Configuration input must never be treated as executable code.

## Canonical configuration

All input mechanisms must produce the same validated configuration model:

```text
v
start
end
fadein
fadeout
volume
loop
autoplay
```

Adapters must not create separate validation or playback implementations. They should parse their input, construct a candidate configuration, and pass it through the canonical validation seam.

## Strict validation rules

- `v` must normalize to a valid 11-character YouTube video ID.
- `start`, `end`, `fadein`, and `fadeout` must be finite, nonnegative numbers.
- `start` must be less than `end`.
- `end` must not exceed the known video duration.
- `fadein + fadeout` must not exceed the segment duration.
- `volume` must be an integer from `0` through `100`.
- URL booleans must use the defined representation, currently `0` or `1`.
- JSON booleans must be actual JSON booleans, not strings such as `"true"` or `"yes"`.
- Unknown fields and unexpected types should be rejected rather than silently accepted.

Reject non-finite numeric values and unsuitable structures, including `NaN`, infinities, arrays, objects, and excessively large numeric representations.

An unresolved End value may remain omitted while video metadata is unavailable, but playback and final export require an effective validated End value.

## Atomic application of imported configuration

Imported configuration must be validated before it changes the current player state:

```text
read input
→ parse input
→ validate format and schema
→ validate configuration
→ produce canonical configuration
→ update controls once
→ update playback state
```

If any step fails, the existing configuration and playback state must remain unchanged. Partially applying malformed input is not permitted.

## No code execution

Configuration data must never be:

- passed to `eval` or similar execution APIs;
- inserted with `innerHTML`;
- interpreted as JavaScript;
- used to create executable script elements;
- used to control arbitrary iframe HTML, script URLs, or player origins.

Use explicit DOM property assignments and text-only rendering for values and messages. Future embedded HTML configuration must be stored as inert data and safely encoded.

## Explicit field extraction

Imported objects must not be merged indiscriminately into application state. Extract only the known configuration fields and reject or ignore unexpected structure according to the chosen schema policy.

This avoids allowing properties such as `__proto__`, `constructor`, or arbitrary nested objects to enter the application state through generic object merging.

## Input size and structure limits

JSON configuration files are expected to be very small. The import path should impose a modest maximum file size, such as 64 KB, before parsing.

The import path should also reject or limit:

- deeply nested JSON;
- arrays where configuration objects are expected;
- excessively long strings;
- duplicate or unexpected fields where strict parsing is required.

## URL parameter handling

URL parameters must be parsed with `URL` and `URLSearchParams`, then validated using the same canonical validator as JSON and UI input.

Generated configuration URLs must also use `URL` and `URLSearchParams` rather than string concatenation. Exported URLs should represent effective validated settings, not arbitrary or stale raw query values.

## YouTube input boundaries

Configuration input may normalize supported YouTube watch, short, embed, or direct-ID forms to an 11-character video ID. It must not control arbitrary:

- iframe HTML;
- iframe URLs;
- player script URLs;
- player variables outside the application’s defined set;
- iframe origins.

The application must retain its fixed YouTube API bootstrap and `origin: window.location.origin` behavior.

## Error handling

Validation errors should be clear and user-facing without exposing stack traces or internal implementation details. Examples include:

- `Configuration file is not valid JSON.`
- `Configuration file has an unsupported format.`
- `Volume must be an integer from 0 to 100.`
- `End must be greater than Start.`
- `Fade-in and fade-out overlap.`
- `The video duration is not available yet.`

Explicitly supplied invalid values should be rejected, not silently clamped. Clamping remains appropriate for intermediate visual drag operations where the UI is maintaining a bounded interaction.

## Threat-model boundary

Because the application is client-only and has no backend:

- A malicious configuration file affects only the importing browser session.
- It cannot access other users’ configurations through the application.
- It can still attempt to cause invalid state, excessive parsing work, or code injection if input handling is unsafe.
- YouTube embedding restrictions and browser security policies remain external constraints.

The minimum defensive standard is therefore: strict schema validation, explicit field extraction, atomic application, bounded input size, no code execution, text-only DOM updates, and one canonical validator shared by every configuration mechanism.
