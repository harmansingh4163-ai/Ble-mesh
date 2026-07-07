# LocalMesh v0.4 — private mesh messaging, no internet, no server, no public room

Phones running LocalMesh form a Bluetooth mesh: every packet floods
phone-to-phone with a TTL hop counter, so two people out of direct range can
still reach each other through phones in between. There are no accounts and
no infrastructure.

**v0.4 removes the open room entirely.** Nothing renders on your screen unless
it comes from a saved contact. Strangers' packets are relayed (that keeps the
mesh alive for everyone) but never shown — spam to the public is impossible
by construction, because there is no "public."

## How people link

- **In person (works in every tier):** ＋ Link shows your QR — your public key,
  nickname, and a random token that expires in ~3 minutes. The other person
  scans (or pastes) it. Their phone saves you instantly; a request carrying
  the token rides the mesh back, and because the token proves they physically
  saw your screen, your phone auto-accepts — even in hidden mode. Both linked,
  one scan.
- **Vouched introduction (tier B):** pick a nearby tier-B person; your phone
  asks each of your contacts (encrypted, individually) whether they'll vouch.
  A mutual contact gets a prompt; if they tap Vouch, their phone sends each of
  you the other's key. Trust flows through someone you both already chose.
- **Open request (tier A):** tier-A people are listed by name; tap to send a
  request that lands in their Requests strip to accept or decline.

## Visibility tiers (picked at start)

| Tier | Beacon contains | Who can start a link |
|------|-----------------|----------------------|
| **C — Hidden** (default) | public key only — strangers see an anonymous fingerprint | QR/pasted code only |
| **B — Friends of friends** | key + nickname | mutual-contact vouch, or QR |
| **A — Open** | key + nickname | anyone nearby may ask, or QR |

Every tier relays traffic identically — hiding costs the network nothing.
Names you see are the ones **you** saved or accepted, not whatever a packet
claims; identity is always the key fingerprint.

## What else is in the box

- **Encrypted everything:** X25519 → HKDF-SHA256 → ChaCha20-Poly1305 per
  message. Relays see fingerprints, sizes, timing — never content.
- **Store & forward:** small packets (hellos, DMs, requests, introductions)
  are cached (~120) and replayed to each newly-joined phone, so messages sent
  while someone was away arrive when the mesh reconnects to them.
- **Photos:** to a contact in direct radio range, a WiFi fast lane — receiver
  starts a local-only hotspot, credentials come back inside an encrypted mesh
  packet, JPEG moves over TCP in seconds, teardown. Anyone farther, or any
  failure: automatic fallback to encrypted chunks over the BLE mesh
  (slow: ~30–60 s for 200 KB, works multi-hop).
- **Rate limiting:** each fingerprint gets ~40 relayed packets/minute through
  this phone; image chunks relay only against a seen header and only up to
  its declared count. A spammer can't make your phone amplify a flood.

## Build

Open the folder in Android Studio, let Gradle sync (pulls Bouncy Castle and
ZXing from Maven Central), Run on 2–3 physical Android 12+ phones. Emulators
have no Bluetooth radio.

## Test order

1. **Link two phones by QR** — both should show a "linked" line within seconds
   of the scan (the confirm rides the mesh, so Start the mesh on both first).
2. **DM both directions** — chip shows `•` (direct); messages show "direct".
3. **Relay** — 3 phones, ends out of range, middle relays: `~` on the chip,
   "2 hops" on messages. The middle phone displays nothing.
4. **Store & forward** — turn phone B off, send it a message from A, bring B
   back near A: the message should arrive on reconnect.
5. **Tier A/B flows** — set one phone to A: it appears under "nearby, not
   linked"; request/accept. Set one to B with a shared mutual: vouch flow.
6. **Photo via mesh**, then **photo via WiFi** (direct contact). WiFi may show
   a system consent sheet on the sender and needs Location ON (Android 12/13)
   on the receiver; every failure falls back to mesh automatically.

## Security model — honest version

Contents of every message/photo are end-to-end encrypted and implicitly
authenticated (static-static X25519 — decrypting proves the sender holds the
key you saved). **Not** protected: forward secrecy (a stolen identity key
decrypts that person's past captured traffic), metadata (relays see
who-talks-to-whom by fingerprint, sizes, timing), and radio presence — even
tier C is *a* trackable fingerprint to someone with a sniffer (fixable later
with rotating identifiers, à la exposure-notification beacons). Keys sit in
SharedPreferences, not hardware keystore. Dedup is the only replay guard.

## Troubleshooting

- **Silently lost messages between specific phones** → small negotiated MTU;
  lower `CHUNK_RAW` in `Packet.kt` (96 is safe) and keep texts short.
- **QR link never confirms** → both meshes must be Started; token may have
  expired (tap New code); or the phones have no BLE link yet (watch link count).
- **WiFi lane never fires** → receiver needs system Location on (A12/13), no
  active tethering; fallback to mesh is automatic and fine.
- **Contacts vanish while phone is pocketed** → OEM battery manager killed the
  service; exempt LocalMesh from battery optimization.
- **`Chip` unresolved / Compose errors on build** → let Android Studio use the
  Compose BOM in `app/build.gradle.kts`; don't downgrade Kotlin.

## Known limits (by design, v0.4)

No forward secrecy yet. No group chats. Images don't store-and-forward.
Tier changes require Stop/Start. Flooding suits rooms/buildings, not stadiums.
iOS can't join (separate radio stack). Removing a contact doesn't tell the
other side.
