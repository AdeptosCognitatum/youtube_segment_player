---
name: async-readiness
description: Design and debug browser workflows that depend on asynchronous player, metadata, or resource readiness; use when first-load behavior differs from warm-load behavior or when callbacks can race with user intent.
---

# Async readiness and state transitions

Use this skill whenever a feature starts work through asynchronous APIs such as the YouTube player, duration metadata, file parsing, network lookups, or dynamically created DOM resources.

## Core rule

Separate intent from readiness.

An action such as “autoplay this configuration” or “start this playlist” is an intent. Player creation, API readiness, video readiness, and duration metadata are separate facts. Store the intent until every required readiness condition is true, then execute it exactly once.

Warm-load success is not evidence that first-load behavior works. Always test both:

- cold path: no player/resource exists yet;
- warm path: the player/resource already exists and is ready.

## Model the transition explicitly

Before changing code, write down the relevant state:

```text
intent: none | play-single | play-playlist
apiReady: false | true
player: absent | created | ready
metadata: unavailable | available
pendingAction: none | action waiting for readiness
```

Identify which callback supplies each transition. Do not infer readiness merely because an object exists. A player object can exist before its API callbacks or duration are usable.

## One owner for deferred actions

Route deferred work through one transition function or one clearly owned readiness path. It should:

1. record the requested intent;
2. create or load the resource if necessary;
3. wait for the required ready event and metadata;
4. perform the action once;
5. clear the pending intent;
6. leave the state consistent for later callbacks.

The cold path and warm path must converge on this same transition. Avoid separate “already loaded” and “first load” implementations that can drift.

## Guard callback races

Asynchronous callbacks may arrive after a newer action has replaced the old one. Use a token, generation, or equivalent ownership check for playback runs and resource replacements. Every callback that can mutate playback must verify that it still owns the current operation.

When a transition intentionally starts a new operation, stop or invalidate the previous timer/callback path before starting the new one.

## Prevent duplicate starts

Autoplay flags, explicit Play actions, readiness callbacks, metadata polling, and playlist transitions must not independently start the same operation. Choose one owner for starting playback and make other paths report readiness to it.

For a playlist, distinguish:

- loading the first item;
- waiting for its metadata;
- starting the item;
- completing the item;
- advancing to the next item.

The next-item transition must be idempotent so an endpoint monitor and a natural `ENDED` callback cannot advance twice.

## Regression loop

For every asynchronous playback change, exercise a tight regression matrix:

1. Empty initial page, then load a configuration with autoplay.
2. Load the same configuration after the player is ready.
3. Load a playlist with autoplay on the first item.
4. Load that playlist again with the player already warm.
5. Advance across a same-video item and a different-video item.
6. Pause, seek, replace the video, and stop during transitions.
7. Confirm invalid input leaves pending intent and current playback state coherent.

The regression must assert the user-visible result—such as “first playlist item starts on the cold path and advances to item two”—not merely that callbacks ran without throwing.

## Completion criterion

The work is complete only when cold and warm paths both reach the same intended result, each deferred action executes once, stale callbacks cannot affect the new operation, and the regression matrix has been run or the unavailable manual seam is documented.
