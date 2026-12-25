# Security notes and limits

## Status

pq-ratchet has not been independently audited. The `ml-kem` crate it depends on has not been either. The tests are the maintainer's own and are not published: unit, integration, property-based, an adversarial suite (replay, skipped-key exhaustion, cross-epoch reordering, session isolation), fuzz targets for header decoding and state loading, and Miri. None of that replaces a review. Do not deploy it for real traffic without one.

There is no formal proof of the construction. The design aims at forward secrecy, break-in recovery and hybrid security, but those are design goals backed by tests, not verified results.

## What the crate gives you

| Property | How |
|---|---|
| Hybrid key derivation | Every root step feeds both an X25519 output and an ML-KEM-768 output into HKDF-SHA256. Recovering the root key takes both. |
| Forward secrecy | Message keys are single use and the chain key moves forward through a one-way KDF. |
| Break-in recovery | Each DH ratchet step brings in a fresh X25519 key and a fresh ML-KEM key pair. |
| Bounded memory | A skipped-key cache capped at 1,000 per step and 2,000 overall. |
| Atomic steps | A failed DH ratchet step leaves the session unchanged. |
| Key hygiene | Secrets are wiped on drop (`zeroize`), `Debug` output does not print key material, no `unsafe` code. |
| Strict parsing | Header and state decoders reject short, truncated, trailing or unknown-flag input. |

## What it does not do

| Gap | What you have to do |
|---|---|
| No encryption | Use the message keys with an AEAD. |
| No authentication | Pass `header.encode()` as AEAD additional data. If you skip this, an attacker can swap in their own encapsulation key or ciphertext. |
| No initial key agreement | Supply the 32-byte shared secret from PQXDH, X3DH or similar. The crate does not authenticate either party. |
| No header encryption | The DH public key, counters, encapsulation key and ciphertext cross the wire in the clear. Anyone watching sees message counts and ratchet steps. |
| No key confirmation | A successful AEAD decryption is the only evidence that both sides agree. |
| No state encryption | `to_bytes()` and the serde output hold every secret in the clear. Encrypt them yourself. |

## Known limits

| Limit | Detail |
|---|---|
| Classical strength at session start | The first root step has no PQ input (32 zero bytes). Early messages are only as strong as X25519 until an encapsulation key and ciphertext have crossed in both directions. A peer that sends no encapsulation key keeps a step classical. |
| Not Signal's protocol | It follows the epoch idea from Signal's SPQR, not the ML-KEM Braid, and does not interoperate with Signal or libsignal. The chain KDF is HKDF where Signal's specification uses HMAC. |
| Header size | Up to 2,313 bytes. Fine for most transports, heavy for constrained ones. |
| Skipped keys | A key held in the skipped-message cache stays valid until used. Messages that were skipped and never delivered keep their keys for as long as the session lives, which is a normal Double Ratchet trade-off. |
| Zeroization is best effort | The crate wipes its own buffers. Copies the compiler or your code make of `MessageKey` bytes are not tracked. |
| Dependency trust | Constant-time behavior and correctness of ML-KEM and X25519 come from `ml-kem` and `x25519-dalek`. The crate adds a constant-time comparison for DH keys and nothing more on that front. |
| Persisted sessions | The state format is v1 with no migration path. A layout change in a later release means old blobs fail to load. |
| License | GPL-3.0-only applies to a library. Projects that link it must be compatible with the GPL. |

## Reporting a problem

Open an issue on <https://github.com/DoingFedTime/pq-ratchet> or <https://sambent.dev/sam/pq-ratchet>. For a vulnerability, avoid posting exploit details in a public issue and ask for a private channel first.
