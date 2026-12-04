---
status: proposed
date: 2026-12-04
---

# 0013. Remote inspectors only through an explicit local bridge

## Context

The pre-go-live environment will expose the Node inspector of the Next.js server through a WebSocket gateway
(HTTPS, authentication, a path prefix). The collector today connects only to targets on loopback with the same port
(audit B-03) and inspects only processes of the same user with consent (audit B-01, ADR 0009). Both rules are right for
local development and block a remote target: the address is not loopback, and the uid of a process on another machine
means nothing locally.

A simulation ([docs/remote-pre-go-live.md](../remote-pre-go-live.md)) showed that a small loopback bridge on the developer's
machine, forwarding to the gateway with the right `Host` and token, makes the collector, the hub and DevTools work unchanged.

## Decision

1. **The collector stays loopback-only.** The B-03 target validation does not change.
2. **Only an explicitly configured bridge talks to a remote host.** `OUTBOUND_REMOTE=<name>=<https url>`, the token from an
   environment variable, TLS verification always on. The bridge listens on 127.0.0.1 and exposes the remote inspector as a local one.
3. **Remote consent replaces the uid check only for ports marked as remote** (`OUTBOUND_REMOTE_PORTS`, set automatically for
   bridge ports). Consent from the process (the network flag or `OUTBOUND_INSPECT=1`) is still required.
4. **Remote processes get safer defaults:** lazy bodies, a "shared environment" warning in `inspector_status`, and removal of
   the hook and workarounds on detach.

## Alternatives considered

- **Allowing remote `ws://`/`wss://` targets directly in the collector.** Fewer parts, but it removes B-03 for everyone and
  puts tokens and TLS handling into the core. Rejected.
- **Plain tunnels only** (`ssh -L`, `kubectl port-forward`). Works with P1 alone and needs no bridge, but depends on the access
  form the infrastructure team chooses; a WebSocket gateway with a token cannot be tunnelled at TCP level.
- **No remote support** (DevTools only). Possible, but leaves agents without data on the environment the team will actually debug.

## Consequences

- A new public configuration surface (`OUTBOUND_REMOTE`, `OUTBOUND_REMOTE_TOKEN`, `OUTBOUND_REMOTE_PORTS`) with security
  documentation; the token must never appear in arguments, logs or tool results.
- The hook uninstall (audit B-12) becomes a requirement, not hygiene.
- e2e tests get a simulated gateway (TLS, token, `Host` rewriting, latency).
