# pq-ratchet

pq-ratchet is a Rust library that derives message keys for a hybrid post-quantum Double Ratchet. Each DH ratchet step mixes an X25519 shared secret with an ML-KEM-768 shared secret (NIST FIPS 203), so an attacker has to break both to learn a session key.

It is a key derivation state machine. It does not encrypt, authenticate, transport or do the initial key agreement. You take the 32-byte message keys it produces and use them with an AEAD of your choice.

The crate is not independently audited. Read [Security notes and limits](Security-notes-and-limits) before using it for anything that matters.

## Pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | Adding the crate, features, minimum Rust version, running the tests |
| [Usage](Usage) | A full two-party exchange, header handling, saving and restoring sessions |
| [How it works](How-it-works) | The key schedule, epochs, header layout, skipped-key cache |
| [Security notes and limits](Security-notes-and-limits) | What the crate does and does not protect, known limits |
| [FAQ](FAQ) | Short answers to the questions that come up first |

## At a glance

| Item | Value |
|---|---|
| Crate | `pq-ratchet` |
| License | GPL-3.0-only |
| Minimum Rust | 1.82 |
| Post-quantum KEM | ML-KEM-768 via the RustCrypto `ml-kem` crate |
| Classical DH | X25519 via `x25519-dalek` |
| KDF | HKDF-SHA256 |
| Unsafe code | forbidden (`#![forbid(unsafe_code)]`) |
| Optional feature | `serde`, for saving session state |

Source: <https://sambent.dev/sam/pq-ratchet> and <https://github.com/DoingFedTime/pq-ratchet>.
