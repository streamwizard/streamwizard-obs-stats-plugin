# StreamWizard OBS Stats — settings

The plugin is **on by default** and needs no configuration. When you want to turn
the stats broadcast off (or back on) there are two ways: a JSON config file
(read at startup) and live obs-websocket vendor requests (no restart). Both write
the same file, so a live change persists across restarts.

Turning the broadcast **off** does more than stop sending events — it also
**disables the per-frame source profiler** inside OBS. The profiler is what
measures per-source CPU/GPU load, and leaving it running continuously is what
makes OBS's memory creep up over a long session. So "disabled" means the plugin
is fully inert with zero ongoing cost.

---

## Config file

Path (created on first save; you can also drop it in ahead of time):

| OS      | Location |
|---------|----------|
| Linux   | `~/.config/obs-studio/plugin_config/streamwizard-obs-stats/config.json` |
| Windows | `%APPDATA%\obs-studio\plugin_config\streamwizard-obs-stats\config.json` |
| macOS   | `~/Library/Application Support/obs-studio/plugin_config/streamwizard-obs-stats/config.json` |

```jsonc
{
  "enabled": true,        // master switch: broadcast stats + run the profiler
  "gpuProfiling": true    // also collect GPU render times (heavier path)
}
```

- **`enabled`** (default `true`) — when `false`, no events are sent and the source
  profiler is left off. The websocket vendor and its requests stay registered, so
  you can still flip it back on remotely.
- **`gpuProfiling`** (default `true`) — when `false`, only CPU tick/render times
  are collected (the `*Gpu*` fields read `0`). Use this if you want per-source CPU
  load without the GPU-timer overhead.

Missing file or missing keys → defaults are used. Edit the file before OBS starts;
it is read once at module load.

### Cloud / templated deployments

To ship an instance with the broadcast pre-disabled, drop a `config.json` with
`"enabled": false` into that path inside the instance's config tree before it
boots. (For the MinIO-templated instances this lives alongside the plugin under
`plugins/streamwizard-obs-stats/` — mirror it into the per-instance config dir the
container syncs.)

---

## Live control over obs-websocket

The plugin registers two vendor requests under vendor name `streamwizard-stats`.
Call them with the standard obs-websocket `CallVendorRequest` request — no restart,
and the new state is written back to `config.json`.

### `GetStatus`

```js
const { responseData } = await obs.call('CallVendorRequest', {
  vendorName: 'streamwizard-stats',
  requestType: 'GetStatus',
});
// responseData → { enabled, gpuProfiling, intervalMs, version }
```

### `SetEnabled`

Send either or both fields; omitted fields are left unchanged. Returns the
resulting state.

```js
// turn the whole broadcast (and profiler) off
await obs.call('CallVendorRequest', {
  vendorName: 'streamwizard-stats',
  requestType: 'SetEnabled',
  requestData: { enabled: false },
});

// keep broadcasting but drop GPU profiling
await obs.call('CallVendorRequest', {
  vendorName: 'streamwizard-stats',
  requestType: 'SetEnabled',
  requestData: { gpuProfiling: false },
});
```

| Field          | Type | Notes |
|----------------|------|-------|
| `enabled`      | bool | Master switch (broadcast + profiler). |
| `gpuProfiling` | bool | GPU timing on/off. Only meaningful while `enabled`. |
