# FAQ

**Is this Signal's SPQR?**
No. Signal's SPQR uses a Sparse Continuous Key Agreement built on an incremental KEM with erasure-coded chunks (the ML-KEM Braid). pq-ratchet uses the epoch idea with plain ML-KEM-768 and puts whole keys and ciphertexts in the headers. It does not interoperate with Signal.

**Can I use it in production?**
Not without your own review. It is unaudited, and so is the `ml-kem` crate under it. See [Security notes and limits](Security-notes-and-limits).

**What do I get out of it?**
A `Header` and a 32-byte `MessageKey` for each message you send, and a `MessageKey` for each header you receive. Everything else is yours.

**Where does the shared secret come from?**
From your key agreement. The crate expects 32 bytes that both sides already share, for example the output of PQXDH or X3DH. The examples use a constant only to keep them short. Never do that in real code.

**Who calls which init function?**
The party who sends first calls `init_sender` with the other side's X25519 ratchet public key. The other party calls `init_receiver` with the matching secret key and must decrypt one message before it can encrypt.

**Why are the headers so big?**
Each header carries an ML-KEM-768 encapsulation key (1,184 bytes), and once a ciphertext is pending, a 1,088-byte ciphertext too. That gives 1,225 bytes for the first message and 2,313 after a round trip.

**What happens when messages are lost or arrive out of order?**
Keys for skipped messages are cached, up to 1,000 per chain step and 2,000 in total. Beyond that you get `TooManySkipped`. A pending ML-KEM ciphertext is repeated in every outgoing header, so losing one message does not stop the post-quantum exchange.

**Are the first messages post-quantum safe?**
No. The first root step has no ML-KEM input, so the start of a session has X25519 strength only. The ML-KEM contribution starts after one round trip of keys and ciphertexts.

**Which AEAD should I use?**
Any 256-bit-key AEAD. ChaCha20-Poly1305 and AES-256-GCM are the usual choices. Pass the encoded header as additional data.

**Can I save a session to disk?**
Yes: `to_bytes()` and `from_bytes()`, or the `serde` feature with a binary format. The data is unencrypted, so encrypt it first.

**Does it work without `std`?**
No. It uses `std::collections::HashMap` and `std::fmt`. It does forbid `unsafe` code.

**Why GPL-3.0?**
That is the license the author chose. If you cannot accept it, this crate is not for you.

**How do I run the tests, benchmarks and fuzzers?**
See [Installation](Installation).
