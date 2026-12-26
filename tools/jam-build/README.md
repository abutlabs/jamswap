# jam-build: JAM services for Graypaper 0.8.1

The SDK for 0.8.1 is on crates.io (`jam-pvm-common` 0.2.0). Its builder is not yet:
`jam-pvm-build` 0.1.28 still targets 0.7.2. `jam-build` is the same pipeline on
polkavm-linker 0.38. Retire it when `jam-pvm-build` 0.2 is published.

In the service's `Cargo.toml`:

```toml
jam-pvm-common = { version = "0.2.0", default-features = false, features = ["service"] }
polkavm-derive = "0.38"
```

Then:

```sh
rustup toolchain install nightly-2025-05-10 --component rust-src   # once
cargo build --release --manifest-path tools/jam-build/Cargo.toml
tools/jam-build/target/release/jam-build <service-crate-dir> --out <dir>
```

It writes `<dir>/<crate>.jam` and prints its blake2b-256 code hash. Commit the service's
`Cargo.lock`: with it, the same source gives the same bytes from any checkout path.

A 0.8.0 blob does not run on a 0.8.1 node, nor the other way round: 0.8.1 inserts the
`compile` host call at 9, and every later call moves up by one. jamswap's own service is
still built for 0.8.0, with [`tools/jam080`](../jam080).
