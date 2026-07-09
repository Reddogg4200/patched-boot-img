---
name: testing-home-sentinel-dashboard
description: How to run and test the Home Sentinel telemetry dashboard (index.html) locally with a mock WebSocket server. Use when verifying dashboard/chart changes in index.html.
---

# Testing the Home Sentinel dashboard locally

`index.html` is a static page that connects to a WebSocket at `${location.protocol==='https:'?'wss':'ws'}://${location.host}/ws`
and consumes two message types:
- `{"type":"backfill","data":[<metric>, ...]}` — sent once on connect.
- `{"type":"metric","data":<metric>}` — streamed live.

A `<metric>` is: `{ timestamp: <ms epoch, number>, cpuLoad: <number>, memUsedPct: <number>, pingMs: <number>, online: <bool, optional> }`.
Points failing validation (non-finite / wrong types) are silently dropped.

## Run a local mock server
The repo has no backend, so serve the page + a mock `/ws` from one Node process. `ws` is not preinstalled:

```bash
mkdir -p ~/mock-sentinel && cd ~/mock-sentinel
npm init -y >/dev/null && npm install ws@8.18.0
# create server.js (see below), then:
node server.js   # serves http://localhost:8787 and ws://localhost:8787/ws
```

`server.js` essentials:
- `http.createServer` returns `fs.readFileSync(<repo>/index.html)` for `/` and `/index.html`.
- `new (require('ws').WebSocketServer)({ server, path: '/ws' })`.
- On connection: send a `backfill` array (~60 points at 2s spacing), then `setInterval(..., 2000)` sending `metric`.
- Make `pingMs` ~120–240 and percentages 0–100 so the separate ping axis is visually obvious.

## What to verify (browser at http://localhost:8787)
- Two Y axes: left percent (~0–100) for CPU/memory, right-hand ms axis for ping.
- Live readout cards (CPU/Memory/Ping) update every ~2s.
- "Follow live" checkbox: when unchecked, panning/zooming into history is NOT reset by incoming points; re-checking snaps back to newest.
- Freshness line under the status: reads "updated Ns ago"; after 10s without data it turns orange: "no data for Ns — stream may be stalled".

## Trigger the stale/disconnect state
Kill the node process (the process cmdline is `node server.js`, so `pkill -f "server.js"` or kill by port: `ss -ltnp | grep 8787`). The socket closes (status → "disconnected — retrying…") and after 10s the freshness line escalates to the stale warning.
