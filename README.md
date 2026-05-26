# sync

**Sync a folder of small JSON-LD resources between your pods/devices** — over
nostr relays, so it works across a **LAN or the public internet** without the
pods having to reach each other directly. One self-contained HTML file, no build.

## Why nostr

Solid's pod-to-pod copy needs hosted pods with real OIDC issuers — local/LAN
pods can't reach or authenticate to each other (the SKILL's "reachability
ceiling"). Nostr relays are public `wss://` buses reachable from any network, so
devices publish/subscribe sync events there instead. Identity is a **did:nostr
"sync key"**: a **temp** key to pair two devices quickly, or your **permanent**
nostr key for durable cross-device sync. Crypto reuses the `nostr` app's
`@noble/secp256k1` (schnorr) approach.

## How it works

- Pick a **folder** (e.g. `public/notes/`) and a **sync key**.
- **Push ↑** — each resource in the folder becomes a **NIP-78 parameterized-
  replaceable event** (kind `30078`, `d`-tag = filename, content = the JSON-LD),
  signed by the sync key. Relays keep only the latest per `(key, filename)`, so
  the relay *is* the shared state.
- **Pull ↓** — query that key's events and write each into the folder on this pod.
- Run Push on one device, Pull on another (sharing the key) → they converge.
  Last-write-wins by event time.

## v1 limits (honest)

- **Small JSON-LD only** — nostr events are size-capped (~60KB here), so it syncs
  PIM data (notes, bookmarks, contacts), **not media** (music/photos/video).
- **Public / plaintext** — events are unencrypted; fine for `/public/` data, but
  it broadcasts to relays. **Encryption (NIP-44) is the first follow-up.**
- **Last-write-wins** — concurrent edits to one file can lose one side; no delete
  propagation yet.
- **Manual** push/pull (no auto-watch yet). Crypto lib loads from `esm.sh`
  (needs network).
- Extensible toward: encryption, auto-sync, tombstones, CRDT, WebRTC for
  offline-LAN (see `peer`), public follow/mirror, and `tunnel`-based direct copy.

## Run

Static — open `index.html`, or install via the **store** to
`/public/apps/sync/`. Sign-in required.

AGPL-3.0-only.
