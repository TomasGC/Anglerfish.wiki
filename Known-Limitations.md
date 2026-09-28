# Known Limitations

## Blocked apps can take a long time to launch

**Symptom**: after activating blocking, opening a blocked app can take much longer than usual to
show its UI — anywhere from several seconds to a couple of minutes, observed on a real device
with a free ad-supported solitaire game.

### Why it happens

Anglerfish's block is a pure black hole (see [[Architecture]]): every packet the blocked app
sends into the tunnel is read and silently discarded, and nothing is ever written back. From the
blocked app's point of view, that looks exactly like being somewhere with no signal at all — not
like a server actively refusing the connection.

The difference matters a lot in practice. A real "no route to host" or "connection refused"
response lets the app's network stack fail in milliseconds. Getting *nothing back at all* means
the app's `connect()` call just sits there until it hits its own timeout — and most apps set that
timeout assuming a slow network, not a dead one. Many free, ad-supported apps also gate their
splash screen behind one or more sequential network calls before rendering anything (ad SDK
initialization, a remote config fetch, an update check) — each one has to individually time out,
one after another, before the app gives up and shows its UI.

This is not a bug specific to Anglerfish. Any full network cutoff behaves this way — turning on
Airplane Mode produces the identical symptom with the identical apps, for the identical reason.
Anglerfish just makes it possible to trigger that behavior for one app at a time instead of the
whole phone.

### Why the current design doesn't avoid it

`AnglerfishVpnService`'s drain loop (`app/src/main/java/app/anglerfish/vpn/AnglerfishVpnService.kt`)
reads raw IP packets off the tunnel file descriptor and discards them — it never parses packet
contents or constructs a reply. That's a deliberate simplicity choice: the entire mechanic is
"read and drop," with no packet inspection, no protocol awareness, and no per-protocol special
casing (see the design spec's "no DNS-based filtering, this is full internet cutoff only"). It's
also the same approach the read-only Raven reference this app's mechanic was adapted from uses.

### Possible improvements (not implemented)

Both of these would require the drain loop to become a real (if minimal) packet parser instead of
a pure sink — a meaningful increase in complexity for a locally-scoped, single-purpose app, which
is why neither has been built yet. Documented here so the tradeoff is a deliberate, revisitable
decision rather than something to accidentally rediscover mid-debugging later.

**1. Reply to DNS queries immediately instead of dropping them.** A large share of the delay is
often DNS resolution — `getaddrinfo()` on Android retries a UDP query several times with
increasing backoff before giving up, and every one of those retries is itself dropped by the
current tunnel. DNS packets are simple enough to parse (a small, well-specified UDP payload), so
the drain loop could recognize outbound port-53 traffic and immediately write back a synthesized
`NXDOMAIN` or `REFUSED` response. That turns "the app is still waiting on its 4th DNS retry" into
"the app's `getaddrinfo()` returns failure in one round-trip" — likely the single biggest win for
the least implementation complexity, since it doesn't touch TCP at all.

**2. Reply to TCP SYN packets with an immediate RST.** For apps that connect directly to an IP
(skipping DNS) or after DNS already failed fast per #1, the TCP handshake itself still hangs the
same way. Recognizing an outbound SYN and synthesizing a matching RST packet back through the
tunnel makes the blocked app's `connect()` fail immediately with `ECONNREFUSED` instead of timing
out — the same technique some other per-app firewall/blocker apps use for a "reject" mode as
opposed to a silent "drop" mode. More involved than #1 (constructing a valid TCP header requires
tracking sequence numbers from the SYN it's replying to), but the fix is local to the drain loop
and doesn't change anything about the VPN mechanic's fundamental approach — no DNS filtering, no
real server, no packet forwarding, still 100% on-device.

Neither change affects `filterUserLaunchableApps`, `AppListViewModel`, or anything outside
`vpn/` — this is purely about how gracefully the tunnel says "no" once an app is already blocked.
