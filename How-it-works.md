# How it works

## Starting point

The classical Double Ratchet mixes a fresh X25519 Diffie-Hellman output into the root key at every DH ratchet step, and a symmetric chain produces one key per message. A large quantum computer running Shor's algorithm breaks X25519, so the DH part alone would not protect later messages.

ML-KEM cannot simply replace DH. It is a one-shot KEM: one side makes an encapsulation key, the other encapsulates to it and returns a ciphertext. It lacks the symmetry of Diffie-Hellman that the ratchet relies on when messages arrive out of order.

## Signal's work, and what this crate takes from it

Signal added post-quantum key agreement at session setup (PQXDH) in 2023, and announced a post-quantum ratchet (SPQR) in October 2025. SPQR is built on a Sparse Continuous Key Agreement (SCKA) that moves through numbered epochs, and its ML-KEM Braid specification uses an incremental KEM and erasure-coded chunks to keep message sizes small.

pq-ratchet follows the epoch idea in a simpler form. It does not implement the ML-KEM Braid. Full encapsulation keys and ciphertexts go in the message headers, which is why headers are 1 to 2 KB. It is not wire compatible with Signal or libsignal.

References: [SPQR announcement](https://signal.org/blog/spqr/), [ML-KEM Braid specification](https://signal.org/docs/specifications/mlkembraid/), [PQXDH specification](https://signal.org/docs/specifications/pqxdh/).

## Key schedule

Three HKDF-SHA256 layers, each with its own info label:

| Step | Input | Output | Info label |
|---|---|---|---|
| Root step | root key (as salt), 64 bytes of `DH output \|\| PQ output` | new root key and a chain key | `pq-ratchet v1 root` |
| Chain step | chain key | next chain key | `pq-ratchet v1 chain-key` |
| Chain step | chain key | message key | `pq-ratchet v1 msg-key` |

The chain step uses HKDF where Signal's Double Ratchet specification uses HMAC with constant bytes. The result is not compatible with libsignal.

## One DH ratchet step

When a header arrives with a DH public key the receiver has not seen, `ratchet_decrypt` does two root-KDF steps:

```
receive: KDF_RK(rk,  DH(old_sk, their_pk) || decaps(our_dk, header.ct))
send:    KDF_RK(rk', DH(new_sk, their_pk) || encaps(header.ek).ss)
```

The new sending chain is for the replies you send next. The ML-KEM ciphertext produced by `encaps` is stored and goes out in your next headers. Then a fresh ML-KEM key pair is generated for the next epoch.

All fallible and panicking operations (decapsulation, encapsulation, key generation) run before any state is changed, so an error leaves the session as it was.

## What is in a header

```
dh_pk (32) | n (4) | pn (4) | flags (1) | [pq_ek (1184)] | [pq_ct (1088)]
```

Integers are little-endian. Flag bit 0 means an encapsulation key is present, bit 1 means a ciphertext is present, and any other bit is rejected.

| Field | Meaning |
|---|---|
| `dh_pk` | Sender's current X25519 ratchet public key |
| `n` | Index of this message in the current sending chain |
| `pn` | Length of the previous sending chain, so the receiver can skip stale messages |
| `pq_ek` | Sender's current ML-KEM-768 encapsulation key |
| `pq_ct` | Ciphertext answering the receiver's most recent encapsulation key |

`ratchet_encrypt` puts the current encapsulation key in every header and repeats a pending ciphertext in every header until the peer's next DH step. A lost message therefore does not stop the PQ exchange. The peer must not assume the ciphertext arrived until it sees the next DH ratchet.

## The first step has no PQ input

`init_sender` runs its first root step before any ML-KEM exchange has happened, so the PQ contribution is 32 zero bytes. The first messages in a new session have classical X25519 strength only. Post-quantum protection starts once a round trip has carried an encapsulation key one way and a ciphertext back. Likewise, if a peer sends no encapsulation key, that step uses zero bytes and the session falls back to classical strength for it.

## Out-of-order delivery

When a message arrives ahead of earlier ones in the same chain, the receiver steps the chain forward and stores the skipped message keys in a cache keyed by `(sender DH key, index)`.

| Limit | Value | Purpose |
|---|---|---|
| `MAX_SKIP` | 1,000 | Maximum gap in one chain step |
| `MAX_SKIP_TOTAL` | 2,000 | Maximum cached keys across all epochs, so a peer cannot force unbounded memory use |

Replays find no key and return `MessageKeyNotFound`, and a cached key is deleted as soon as it is used.

## Session state

`to_bytes()` writes a versioned blob (format byte `0x01`): the DH secret, the remote DH key, the root and chain keys, the counters, every cached skipped key, the ML-KEM decapsulation key (2,400 bytes), the encapsulation key and the pending ciphertext. `from_bytes()` validates lengths and rejects unknown versions. Secret fields are zeroed when the value is dropped.
