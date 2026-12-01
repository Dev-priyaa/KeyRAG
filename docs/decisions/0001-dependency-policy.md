# D-0001: Zero-Dependency Engine Policy

## Title
Zero crates.io Dependencies in the Engine Workspace

## Status
Accepted (2026-12-01)

## Context
KeyRAG is a native Rust and C retrieval engine intended to be embedded into diverse host environments via a C ABI (`kr-capi`) as well as run standalone (`kr-cli`). External crate trees introduce transitive supply-chain risk, audit overhead, unpredictable compile times, and hidden allocations or threading behavior on the hot path.

## Options
1. **Allow curated crates.io dependencies** (e.g., `serde`, `rayon`, `libc`, `memmap2`) in the engine workspace.
2. **Zero crates.io dependencies in the engine workspace**, including build and dev dependencies, relying solely on `std`, `core`, `alloc`, and our own C/Rust kernels. External decoders (PDF, `ffmpeg`, speech recognition) run only as separate ingest-time tools and are never linked into the engine.

## Decision
Adopt **Option 2**: zero crates.io dependencies in the engine workspace, including `build-dependencies` and `dev-dependencies`. External decoders (PDF, `ffmpeg`, speech recognition) are permitted only as separate ingest-time tools, never linked into the engine. Relaxing this policy for any crate requires a new decision record.

## Consequences
- Full control of the hot path, memory layout, and SIMD/FFI boundaries.
- Minimal attack surface and straightforward security/license auditability.
- Easy embedding in C/C++, Python, and other runtimes without dependency conflicts.
- Format parsers, mmap wrappers, CLI argument parsing, and test harnesses must be implemented in-tree.

## Revisit when
A workspace crate has a demonstrated need for an external dependency (for example, a complex protocol or hardware interface) whose in-tree maintenance cost outweighs the auditability and embedding benefits; any exception must be proposed in a new decision record.
