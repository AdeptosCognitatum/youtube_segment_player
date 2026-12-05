# Configuration JSON Schemas

## Purpose

JSON files provide a portable way to save and reload YouTube Segment Player configurations. The format is deliberately versioned and extensible so that future playlist support can be added without changing the canonical playback configuration model.

JSON is data only. Imported content must never be executed as JavaScript or interpreted as HTML.

## Common document envelope

Every supported document uses these top-level fields:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `format` | string | yes | Must be `youtube-segment-player` |
| `version` | integer | yes | Schema version, initially `1` |
| `type` | string | yes | Document kind: `configuration` or `playlist` |

The explicit `type` discriminator avoids ambiguous detection and permits the single-configuration and playlist formats to evolve together.

## Single-configuration document

Version 1 example:

```json
{
  "format": "youtube-segment-player",
  "version": 1,
  "type": "configuration",
  "configuration": {
    "v": "5d12mfIvBGw",
    "start": 70,
    "end": 90,
    "fadein": 2,
    "fadeout": 5,
    "volume": 80,
    "loop": false,
    "autoplay": false
  }
}
```

The `configuration` object is the canonical playback configuration:

| Field | Type | Meaning |
| --- | --- | --- |
| `v` | string | Normalized 11-character YouTube video ID |
| `start` | number | Absolute segment start in seconds |
| `end` | number | Absolute segment end in seconds |
| `fadein` | number | Fade-in duration in seconds |
| `fadeout` | number | Fade-out duration in seconds |
| `volume` | integer | Normal volume from 0 through 100 |
| `loop` | boolean | Whether the individual segment repeats |
| `autoplay` | boolean | Whether playback should be attempted when ready |

Times remain numeric seconds in JSON. The UI may display Start and End as `HH:MM:SS` timecodes, but the file format uses seconds for precision and consistency with URL parameters and the internal playback model.

The application supports `type: configuration` documents and, separately, named `type: playlist` documents.

## Future playlist document

Version 1 playlist documents use this shape:

```json
{
  "format": "youtube-segment-player",
  "version": 1,
  "type": "playlist",
  "name": "Presentation clips",
  "items": [
    {
      "name": "Opening",
      "configuration": {
        "v": "5d12mfIvBGw",
        "start": 70,
        "end": 90,
        "fadein": 2,
        "fadeout": 5,
        "volume": 80,
        "loop": false,
        "autoplay": false
      }
    },
    {
      "name": "Example",
      "configuration": {
        "v": "anotherVideoId",
        "start": 120,
        "end": 145,
        "fadein": 0,
        "fadeout": 3,
        "volume": 70,
        "loop": false,
        "autoplay": false
      }
    }
  ]
}
```

Playlist rules:

- `items` is an ordered array; array order defines playback order.
- Each item contains one canonical `configuration` object.
- `name` is optional metadata for display and organization.
- `title` is optional video-title metadata for display; it may be refreshed from YouTube and does not affect playback validity.
- `name` and playlist-level metadata do not affect playback validity.
- Nested playlists are not supported.
- The application policy limit is 20 items per playlist.
- Empty playlists should be rejected unless a future UI explicitly gives them meaning.
- The playlist is valid only if every item is valid.

Playlist JSON save/load is supported. Loading validates the complete playlist before replacing the current playlist and then loads the first item into the normal editor. Shuffle mode is intentionally out of scope; playlist order is deliberate and follows the `items` array.

## Validation

Every configuration object, whether standalone or inside a playlist, must pass the canonical validation rules:

- `v` normalizes to a valid 11-character YouTube ID.
- `start`, `end`, `fadein`, and `fadeout` are finite, nonnegative numbers.
- `start < end`.
- `end` does not exceed known video duration.
- `fadein + fadeout` does not exceed the segment duration.
- `volume` is an integer from 0 through 100.
- `loop` and `autoplay` are actual JSON booleans.
- An effective End value is required before playback or final export.

Unknown fields and incorrect types should be rejected or handled according to the strict import policy documented in [DEFENSIVE_INPUT_PARAMETER_VALIDATION.md](DEFENSIVE_INPUT_PARAMETER_VALIDATION.md).

Import must be atomic: parse and validate the complete document before applying any settings. A malformed playlist must not partially apply valid earlier items.

## Playlist autoplay and loop semantics

Playlist sequencing is intentionally separate from individual configuration autoplay:

- `configuration.autoplay` describes an individual clip’s initial playback attempt.
- Future playlist autoplay should be controlled by a playlist-level action or playlist-level setting.
- A user gesture may still be required to start the first clip because of browser autoplay policy.
- Per-clip `loop` requires an explicit future rule because an infinitely looping item would prevent the playlist from advancing.

The current playlist player disables per-item Loop and Autoplay while sequencing so that playback advances reliably. Possible future policies include finite repeat counts or playlist-level looping, but shuffle mode is not part of the current user story.

## Versioning and migration

`version: 1` is the initial schema. Future versions may add metadata, playlist controls, or new configuration fields.

Importers should:

1. Verify `format`.
2. Verify that `version` is supported.
3. Select validation based on `type` and `version`.
4. Migrate older supported versions into the current canonical model when possible.
5. Reject unsupported future versions without changing current state.

The schema should evolve through explicit migrations rather than silently guessing the meaning of fields.
