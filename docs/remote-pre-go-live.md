# Remote inspector on the pre-go-live environment — tests and plan (2026-12-04)

The infrastructure team will expose a WebSocket to the Node inspector (Chrome DevTools Protocol) of the Next.js
server on the pre-go-live environment. This document records what we tested in a simulation, what the tool can do
today, what it cannot, the questions for the infrastructure team, and the implementation plan.

Background: [staging-built-app.md](staging-built-app.md) (why not on a shared staging, OpenTelemetry for permanent visibility).
Pre-go-live with a deliberately exposed, access-controlled inspector is the "dedicated instance" compromise from that document.

## Short answer

- **Chrome DevTools** will work as soon as the gateway is set up correctly (one gateway setting is critical, see R1).
- **Our MCP tool and `outbound-hub` do not work with a remote inspector today**, on purpose: the collector connects only to
  loopback (audit B-03) and inspects only processes of the same user (audit B-01).
- A **local bridge** (a loopback endpoint on the developer's machine that forwards to the remote gateway) makes everything work:
  a prototype passed the full scenario through TLS, a token and 40 ms of added latency each way. Implementation plan below.

## Simulation

Container, Node 24.22.3. A test app (the same as in the e2e tests) runs as a **different user** (`nobody`, like a process on
a remote server) with `--experimental-network-inspection --inspect=127.0.0.1:9333`. In front of it, a simulated
pre-go-live gateway: HTTPS on `preprod.example.test` with a self-signed certificate, path prefix `/inspector`, a token
(`Authorization: Bearer …` or `?token=…`), optionally 40 ms of delay in each direction.

| # | Experiment | Result |
|---|---|---|
| R1 | Gateway forwards the original `Host` (`preprod.example.test`, like nginx `proxy_set_header Host $host`) | ❌ the Node inspector answers **400 "WebSockets request was expected"** to both `/json/list` and the WebSocket upgrade. Node accepts only a `Host` that is an IP address or `localhost` (DNS rebinding protection). |
| R2 | Gateway rewrites `Host` to `127.0.0.1:<inspector port>` | ✅ `/json/list` and the WebSocket work (`Runtime.evaluate` returned uid 65534, Node 24.22.3, the network flag). Without the token: 401. |
| R3 | `/json/list` through the gateway | ⚠️ `webSocketDebuggerUrl` and `devtoolsFrontendUrl` point to `127.0.0.1:9333` (Node builds them from the `Host` it got), so they are useless to a remote client as they are. |
| R4 | A plain TCP tunnel (like `ssh -L` / `kubectl port-forward`) + our collector | ⚠️ discovery works (Node builds correct local URLs through a tunnel), but the collector **skips** the process: `skipped: "other_user"` (uid 65534 ≠ local uid). The uid check (audit B-01) makes no sense across machines. |
| R5 | Prototype **bridge** (loopback `127.0.0.1:9241` → `https://…/inspector` with the token, `Host` rewritten, URLs in `/json/list` rewritten) + collector with remote consent (prototype) | ✅ attach in 0.9 s; `network_inspection: true`, `page_correlation: true`, the nodejs/node#66551 workaround installed; 11 requests on 5 page requests with the same verdicts as locally (`/seq` sequential ~460 ms, `/par` parallel 160 ms, `/err` error); bodies available; call site `get @ fake-app.mjs:5:18` (a path on the server). |
| R6 | `outbound-hub` through the bridge | ✅ the app listed by name; `Runtime.evaluate` through hub → bridge → gateway → inspector works, so `chrome://inspect` works too. |
| R7 | Bridge dropped and restarted (VPN or tunnel drop) | ✅ the collector loses the app and attaches again on its own; analysis works afterwards (the hook and the workaround are idempotent). |

Simulation scripts (outside the repository): `gateway.mjs` (the gateway), `bridge.mjs` (the bridge prototype), `expE.mjs` (the scenario).

## What this means

1. **The gateway must rewrite `Host`** to `127.0.0.1:<port>` (or `localhost:<port>`) for both HTTP and the WebSocket upgrade.
   This is the single most likely reason for "DevTools does not connect".
2. **Chrome DevTools without our tools:** open
   `devtools://devtools/bundled/js_app.html?experiments=true&v8only=true&wss=<host>/<path>/<id>` (the `wss=` parameter).
   The DevTools frontend cannot add headers, so the token must be accepted in the query string, a cookie, or access must come
   from the network (VPN, IP allowlist). The `<id>` changes on every process restart, so `/json/list` must be exposed too.
3. **Our tool needs two changes** (plan below): a local bridge for remote targets, and explicit remote consent instead of the uid check.
4. **Risks of a shared pre-go-live** stay as in [staging-built-app.md](staging-built-app.md): the inspector is remote code
   execution, traffic of all testers is visible (and goes to the model provider through MCP), DevTools alone can trigger
   nodejs/node#66551, several instances behind a load balancer each need their own inspector. One more: **our hook and the
   #66551 workaround stay in the remote process after we detach** until it restarts (audit B-12, still open).

## Questions for the infrastructure team

1. **Form of access:** is `/json/list` (and `/json/version`) exposed, or only one WebSocket URL? The target id changes on every
   restart, so without `/json/list` every restart needs a new URL.
2. **`Host` rewriting** on the gateway to `127.0.0.1:<port>` for HTTP and the WebSocket (R1).
3. **Authentication:** header token, query token, cookie, mTLS, VPN or IP allowlist? (DevTools in the browser cannot send headers.)
4. **Instances:** how many processes/pods run the app; one inspector per pod; how to reach a specific pod (separate paths)?
5. **Node and flags:** Node version (≥ 24 required); is the process started with `--experimental-network-inspection`
   (without it the DevTools Network tab is empty, and our tool sees no traffic)? `next start --inspect` or `node server.js` (standalone)?
6. **Inspector address on the server:** only `127.0.0.1` inside the container/pod, never `0.0.0.0` on a reachable interface.
7. **Who has access**, for how long, and is access logged? The inspector allows running any code in the process.
8. **Data:** real or test data, other testers' traffic? May it reach an AI model provider (our MCP), or DevTools only?
9. **Code injection:** is it acceptable that our tool installs a small hook and the #66551 workaround in the process (they stay until restart)?
10. **Source maps:** are server source maps available in the build (for readable call sites), and the Next.js version.

## Implementation plan

| Step | What | Size |
|---|---|---|
| P1 | **Remote consent.** `OUTBOUND_REMOTE_PORTS` (collector and hub): processes on these local ports are treated as remote — the uid check is skipped, while the network flag / `OUTBOUND_INSPECT=1` is still required. `inspector_status` marks them `remote: true` with a warning about a shared environment. Covers the `ssh -L` / `kubectl port-forward` path right away. | S |
| P2 | **Bridge** (`outbound-bridge` and as an option of `outbound-hub` / `startHub`): `OUTBOUND_REMOTE=preprod-web=https://host/inspector`, token from `OUTBOUND_REMOTE_TOKEN` (never in arguments or logs), token in a header or the query string, TLS verification on (`NODE_EXTRA_CA_CERTS` for internal CAs), `Host` and URL rewriting, loopback only. The ports of the bridge are added to `OUTBOUND_REMOTE_PORTS` automatically. The simulated gateway becomes an e2e test. | M |
| P3 | **Safe defaults for remote targets:** `OUTBOUND_BODIES=lazy` for remote processes, an uninstall of the hook and the workaround on detach (closes audit B-12 at least for remote use), a warning in the status. | S/M |
| P4 | **Built app on the Mac** (`next build` + `outbound-next start --inspect=9230`, and standalone `server.js`): page assignment, call-site quality with minified chunks, server source maps. Pending from [staging-built-app.md](staging-built-app.md). | S |
| P5 | **Trial on pre-go-live** with one developer, after the answers to the questions above: DevTools first, then the bridge and MCP. | S |
| — | Security: a new decision record ([ADR 0013](adr/0013-remote-inspectors-through-local-bridge.md)) — the collector stays loopback-only; only the explicitly configured bridge talks to a remote host. | — |

Order: answers from the infrastructure team → P1 + P4 (independent of the answers) → P2 + P3 (depend on the access form) → P5.
