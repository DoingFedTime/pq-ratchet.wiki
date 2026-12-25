# Installation

## Add the crate

```toml
[dependencies]
pq-ratchet = "0.2"
```

To save session state through serde, turn on the feature:

```toml
pq-ratchet = { version = "0.2", features = ["serde"] }
```

You will also want a random number generator and an X25519 crate to create the receiver's ratchet key. The examples on these pages use `rand` 0.8 and `x25519-dalek` 2 with its `static_secrets` feature:

```toml
rand = "0.8"
x25519-dalek = { version = "2", features = ["static_secrets"] }
```

## Requirements

| Requirement | Detail |
|---|---|
| Rust | 1.82 or newer (`rust-version` in `Cargo.toml`) |
| Platform | Anything the dependencies support. The crate itself uses `std` (`HashMap`, `fmt`), so it is not `no_std`. |
| RNG | Any `rand_core` 0.6 `CryptoRngCore`, for example `rand::thread_rng()` |

## Build from source

```
git clone https://sambent.dev/sam/pq-ratchet
cd pq-ratchet
cargo build --release
```
