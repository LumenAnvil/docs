# Installation

Install the tools you need for your Soroban workflow. Lumenprint and Lumenscan are native Rust command-line tools; Lumengate is a smart contract, not a CLI.

Install Rust using [rustup](https://rustup.rs/). You also need Git to clone the repositories.

For contract development, use Rust 1.91 or newer and install the target and the Stellar CLI version documented by the tool repositories:

```bash
rustup update stable
rustup target add wasm32v1-none
cargo install --locked stellar-cli@27.1.0
```

These contract prerequisites are shared by Lumenprint-generated projects and Lumengate. For Lumenscan alone, skip the contract target and Stellar CLI.

## Lumenprint

Use the shared contract prerequisites above to build generated projects.

Install the scaffold CLI:

```bash
git clone https://github.com/LumenAnvil/lumenprint
cd lumenprint
cargo install --path .
lumenprint list
```

See the [Lumenprint quickstart](lumenprint/quickstart.md) to generate and build a contract.

## Lumenscan

Use Rust 1.85 or newer. You do not need the Stellar CLI or contract build target to inspect WASM files.

```bash
git clone https://github.com/LumenAnvil/lumenscan
cd lumenscan
cargo install --path .
lumenscan --help
```

See the [Lumenscan quickstart](lumenscan/quickstart.md), or use the [browser version](lumenscan/web.md) without installing the CLI.

## Lumengate

Use Rust 1.91 or newer, the `wasm32v1-none` target, and Stellar CLI 27.1.0, as documented in the contract repository.

```bash
git clone https://github.com/LumenAnvil/lumengate
cd lumengate
stellar contract build
```

The build writes `target/wasm32v1-none/release/lumengate.wasm`. Do not use `cargo install` for this contract.

See the [Lumengate quickstart](lumengate/quickstart.md) for testing and deployment.
