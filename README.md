# Momken Sandbox Client

**NATS client and shared protocol types for Momken sandbox orchestration.**

This crate is derived from [Wacht Sandbox Client](https://github.com/wacht-platform/sandbox-client). It provides typed request/reply communication, protocol types, affinity helpers, placement logic, and sandbox handles for the Momken agent runtime.

The sandbox daemon is a separate component. Do not enable sandbox execution until its source, image provenance, isolation boundary, network policy, and secret handling have been independently verified.

## Development

```bash
cargo test
cargo check
```

## Attribution and license

Derived from **Wacht Sandbox Client**. Preserve upstream notices and identify Momken modifications.

Licensed under **Apache License 2.0**. See [LICENSE.md](./LICENSE.md).
