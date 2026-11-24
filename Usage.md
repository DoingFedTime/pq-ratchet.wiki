# Usage

All of the code on this page was compiled and run against the crate.

## A full exchange

```rust
use pq_ratchet::{Header, HybridRatchet, RatchetError};
use rand::thread_rng;
use x25519_dalek::{PublicKey, StaticSecret};

fn main() -> Result<(), RatchetError> {
    let mut rng = thread_rng();

    // 32 bytes from your key agreement (PQXDH, X3DH or anything equivalent).
    let shared_secret = [7u8; 32];

    // Bob's ratchet key. Alice learns the public half from his prekey bundle.
    let bob_sk = StaticSecret::random_from_rng(&mut rng);
    let bob_pk = PublicKey::from(&bob_sk);

    let mut alice = HybridRatchet::init_sender(&shared_secret, bob_pk.as_bytes(), &mut rng);
    let mut bob = HybridRatchet::init_receiver(&shared_secret, bob_sk, &mut rng);

    // Alice -> Bob
    let (header, mk_alice) = alice.ratchet_encrypt(&mut rng)?;
    let wire = header.encode();                  // use as AEAD additional data
    let header = Header::decode(&wire)?;         // Bob parses it from the wire
    let mk_bob = bob.ratchet_decrypt(&header, &mut rng)?;
    assert_eq!(mk_alice.as_bytes(), mk_bob.as_bytes());

    // Bob -> Alice
    let (h2, k2) = bob.ratchet_encrypt(&mut rng)?;
    let k2_alice = alice.ratchet_decrypt(&Header::decode(&h2.encode())?, &mut rng)?;
    assert_eq!(k2.as_bytes(), k2_alice.as_bytes());

    Ok(())
}
```

## API summary

| Item | Purpose |
|---|---|
| `HybridRatchet::init_sender(&shared_secret, &peer_dh_pk, &mut rng)` | Start as the party who sends first. Can call `ratchet_encrypt` straight away. |
| `HybridRatchet::init_receiver(&shared_secret, our_dh_sk, &mut rng)` | Start as the party who receives first. Must decrypt one message before it can encrypt. |
| `ratchet_encrypt(&mut rng)` | Returns `(Header, MessageKey)` for the next outgoing message. |
| `ratchet_decrypt(&header, &mut rng)` | Returns the `MessageKey` for an incoming header. Handles new DH keys, reordering and the PQ exchange. |
| `Header::encode()` / `Header::write_to(&mut buf)` | Canonical bytes of a header. `write_to` appends to an existing buffer. |
| `Header::decode(&bytes)` | Parses a header and rejects short, truncated, trailing or unknown-flag input. |
| `MessageKey::as_bytes()` | The 32-byte key. Zeroed when the value is dropped. |
| `our_dh_pk()` / `our_pq_ek()` | The current X25519 public key and ML-KEM encapsulation key. |
| `to_bytes()` / `from_bytes(&bytes)` | Save and restore the full session state. |
| `MAX_SKIP`, `MAX_SKIP_TOTAL` | Skipped-message limits: 1,000 per chain step, 2,000 in the cache overall. |

## Using the keys

The crate hands you a 32-byte `MessageKey` per message. Key an AEAD such as ChaCha20-Poly1305 or AES-256-GCM with `mk.as_bytes()`, and pass `header.encode()` as the additional data so the header is authenticated along with the ciphertext. On the receiving side, a failed AEAD decryption means the keys do not match or the message was altered. Report it. Do not retry silently.

There is no key confirmation step in the crate. The first successful AEAD decryption is the only proof that both sides derived the same keys.

## Header sizes

Headers are large because ML-KEM material travels in them. Measured from the example above:

| Message | Header bytes |
|---|---|
| Alice's first message | 1,225 (41 fixed bytes plus Alice's 1,184-byte encapsulation key) |
| Bob's reply, and later messages in the same chain | 2,313 (adds a 1,088-byte ciphertext) |

Budget for that in your transport.

## Saving and restoring a session

```rust
let blob = alice.to_bytes();                       // Zeroizing<Vec<u8>>, 4,853 bytes in the example above
// encrypt `blob` before it touches disk
let alice = HybridRatchet::from_bytes(&blob)?;
```

The blob holds every secret key in the session in the clear, so encrypt it yourself. The format is versioned (v1) and there is no migration path between crate versions that change the layout.

With the `serde` feature, `HybridRatchet` implements `Serialize` and `Deserialize` as a single byte string. Use a binary format such as bincode, postcard or MessagePack. Text formats copy the key bytes into strings that are not wiped on drop.

## Errors

`RatchetError` variants you can hit in normal use:

| Variant | Cause |
|---|---|
| `NoSendingChain` | A receiver called `ratchet_encrypt` before decrypting any message |
| `NoReceivingChain` | A decrypt was attempted before a receiving chain existed |
| `TooManySkipped(n)` | The gap would exceed `MAX_SKIP` or push the cache past `MAX_SKIP_TOTAL` |
| `MessageKeyNotFound` | Replay, or a message older than what the cache still holds |
| `MalformedHeader(why)` | `Header::decode` rejected the bytes |
| `MalformedState(why)` | `from_bytes` rejected the blob |

`EncapFailed`, `DecapFailed`, `InvalidPqEk` and `InvalidPqCt` exist for future ML-KEM backends. With the current `ml-kem` crate they are not reachable: it accepts any correctly sized encapsulation key, and decapsulation of a bad ciphertext returns a pseudorandom secret instead of an error.
