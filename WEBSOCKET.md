# StreamWizard OBS Stats — WebSocket protocol

This plugin broadcasts OBS performance and streaming stats over **OBS's built-in
obs-websocket server** (the one under *Tools → WebSocket Server Settings*, default
port `4455`). It emits obs-websocket **vendor events** — it does **not** run a
server of its own.

A client (e.g. a dashboard) connects to obs-websocket like any other client,
subscribes to vendor events, and receives stats messages on a fixed interval
(~1 s). The plugin is **headless and always on** — no dock, no settings.

> Requires obs-websocket (bundled with OBS since v28). If it isn't available the
> plugin logs `obs-websocket not found; stats broadcast disabled` and does
> nothing else.

> **Enabling/disabling:** the broadcast is on by default. It can be turned off
> (which also stops the per-frame profiler) via a config file or the
> `GetStatus` / `SetEnabled` vendor requests — see [`SETTINGS.md`](SETTINGS.md).

---

## Connecting (obs-websocket protocol v5)

1. Open a WebSocket to `ws://<host>:4455`.
2. Complete the standard obs-websocket **Identify** handshake (with auth if a
   password is set).
3. Subscribe to **vendor events** — in `Identify` set `eventSubscriptions` to
   include the `Vendors` flag (`1 << 9` = `512`), e.g.
   `eventSubscriptions = (1 << 0) | (1 << 9)`.

You then receive `VendorEvent` (op `5`) messages. Filter for ours:

- `vendorName` = `"streamwizard-stats"`
- `eventType`  = `"SourceStats"` **or** `"OutputStats"`
- `eventData`  = the payload described below

```js
import OBSWebSocket, { EventSubscription } from 'obs-websocket-js';

const obs = new OBSWebSocket();
await obs.connect('ws://localhost:4455', 'PASSWORD_OR_UNDEFINED', {
  eventSubscriptions: EventSubscription.General | EventSubscription.Vendors,
});

obs.on('VendorEvent', ({ vendorName, eventType, eventData }) => {
  if (vendorName !== 'streamwizard-stats') return;
  if (eventType === 'SourceStats') renderLoadTree(eventData);
  if (eventType === 'OutputStats') renderHealth(eventData);
});
```

---

## Event 1 — `SourceStats` (per-source/scene/filter load)

```jsonc
{
  "frameTime": 16.67,   // target frame interval in ms (1000 / output FPS)
  "sources": [ /* array of node objects (see below) */ ]
}
```

`sources` is the list of **top-level scenes**. Each node may contain a `children`
array of more nodes (same shape): a scene contains its items; a group contains
its items; every source contains its filters. A scene used inside another scene
appears both as its own top-level node and nested under its parent — **dedupe by
`uuid`** if you need each source counted once.

### Node object

| Field         | Type   | Notes |
|---------------|--------|-------|
| `name`        | string | The source's user-facing name. |
| `category`    | string | Stable, locale-independent: `scene`, `group`, `source`, `filter`, `transition`. **Use this for logic.** |
| `displayName` | string | The specific kind, localized (e.g. "Browser", "Display Capture"). Display only. |
| `kindId`      | string | Unversioned OBS source id (e.g. `browser_source`). Present for inputs only. |
| `uuid`        | string | OBS source UUID. Present when resolvable. |
| `width`       | int    | Source width in px. |
| `height`      | int    | Source height in px. |
| `active`      | bool   | Source is active (on program). |
| `rendered`    | bool   | Source is currently being shown/rendered. |
| `enabled`     | bool   | Scene-item visible / filter enabled. |
| `async`       | bool   | Async video source (capture/media). Drives the async fields. |
| `filter`      | bool   | This node is a filter. |
| `private`     | bool   | Private/internal source. |
| `childCount`  | int    | Number of direct children. |
| `children`    | array  | Child nodes (may be empty). |

#### Timing / load fields

All durations are in **milliseconds**; percentages are of the frame budget
(`0`–`100+`). Before the profiler has data for a node the numbers read `0`.

| Field             | Notes |
|-------------------|-------|
| `tickAvg`/`tickMax` | Per-frame tick (logic) time. |
| `renderAvg`/`renderMax`/`renderTotal` | CPU render time (avg, max, sum of passes/frame). |
| `renderGpuAvg`/`renderGpuMax`/`renderGpuTotal` | GPU render time. `0` on macOS (no GPU profiling). |
| `total`           | `tickAvg + renderTotal + renderGpuTotal`. |
| `cpuPercentage`   | `(renderTotal + tickAvg) / frameInterval * 100`. |
| `gpuPercentage`   | `renderGpuTotal / frameInterval * 100`. |
| `totalPercentage` | `total / frameInterval * 100`. |

For filters, the render figures have the filter's target subtracted, so they
reflect the filter's own added cost.

#### Async fields (only when `async` is `true`)

`asyncInputFps`, `asyncRenderedFps` (frames/second); `asyncInputBest`,
`asyncInputWorst`, `asyncRenderedBest`, `asyncRenderedWorst` (frame intervals, ms).

---

## Event 2 — `OutputStats` (instance health)

One object per tick, grouped by area. Sub-objects/fields are present only when
the relevant handle exists (e.g. encoder blocks only while streaming).

```jsonc
{
  "streaming": {
    "active": true,
    "reconnecting": false,
    "kbps": 5980.4,            // outgoing bitrate (delta of bytes over time)
    "totalBytes": 734003200,
    "droppedFrames": 12,       // dropped due to network congestion (cumulative)
    "totalFrames": 54000,
    "dropPercent": 0.022,
    "congestion": 0.04,        // 0.0 (none) .. 1.0 (fully congested)
    "connectTimeMs": 38,
    "encodeSkippedFrames": 3,  // skipped due to encoding lag (cumulative)
    "encodeTotalFrames": 54010,
    "encodeLagPercent": 0.0056,
    "videoEncoder": { "id": "obs_x264", "codec": "h264", "width": 1920, "height": 1080, "bitrate": 6000 },
    "audioEncoder": { "id": "ffmpeg_aac", "codec": "aac", "bitrate": 160 }
  },
  "recording": {
    "active": false,
    "totalBytes": 0,           // present when a recording output exists
    "diskFreeBytes": 482103762944
  },
  "render": {
    "activeFps": 60.0,
    "targetFps": 60.0,
    "avgFrameRenderMs": 2.1,
    "totalFrames": 120345,     // compositor frames rendered (cumulative)
    "laggedFrames": 4,         // render-side lagged frames (cumulative)
    "renderLagPercent": 0.0033
  },
  "system": {
    "cpuPercent": 18.7,        // this OBS process
    "memoryRssBytes": 612368384,
    "sysTotalBytes": 16777216000,
    "sysFreeBytes": 9214783488
  },
  "session": {
    "streaming": true,
    "recording": false,
    "studioMode": false,
    "programScene": "Main Scene",
    "previewScene": "Intro",   // present only in studio mode
    "transition": "Fade"
  }
}
```

### Field reference

**`streaming`** — from the active streaming output. `kbps` is computed as the
delta of total bytes between ticks (the first tick after going live reports `0`).
`droppedFrames`/`dropPercent` reflect **network** drops; `encodeSkippedFrames`/
`encodeLagPercent` reflect **encoder** lag. `congestion` is OBS's network gauge.
`bitrate` inside the encoder blocks is the *configured* target (kbps), distinct
from the measured `kbps`.

**`recording`** — `active` plus, when a recording output exists, `totalBytes`
written and `diskFreeBytes` on the recording volume.

**`render`** — global compositor stats: actual vs target FPS, average render time
per frame, and render-side lagged-frame counters.

**`system`** — this OBS process's CPU % and resident memory, plus host total/free
RAM (all bytes).

**`session`** — streaming/recording/studio-mode flags and current program/preview
scene + transition names.

---

## Notes

- **Cadence:** both events are emitted once per interval (~1 s). Counters such as
  `totalBytes`, `*Frames`, `droppedFrames` are **cumulative**; rates (`kbps`,
  `*Percent`) are derived per tick.
- **Missing fields:** anything that doesn't apply is omitted (no encoder blocks
  when not streaming, no `previewScene` outside studio mode). Treat missing
  numbers as `0`/unknown.
- **Stateless by design:** the load tree is rebuilt fresh each tick from a live
  enumeration of OBS sources — the plugin keeps no per-source state between ticks.
