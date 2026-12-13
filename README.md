# Diagnostic build for skuza-oss/vodka issue #1223

`vodka-diag.exe` is an **unofficial test build**, not a VODKA release and not made by the VODKA maintainers. It exists for one measurement on one PC and this branch is meant to be deleted afterwards.

- Source: VODKA v0.7.0 (`ad61e45`) plus one commit, `7efb160`, on the branch `diag/stage-free-hitch` of this fork (GPL-3.0, as VODKA).
- Build: `cargo build --release --locked -p larp --target x86_64-pc-windows-msvc` with `RUSTFLAGS=-C target-cpu=x86-64-v3`, fat LTO and one codegen unit (the flags of `scripts/build-release.ps1`), Rust 1.98.1, cross-compiled on Linux with cargo-xwin.
- Build id: `VODKA-BUILD-ID:7efb160e130c-20261213073334`
- SHA-256: see `SHA256SUMS.txt`

What it adds to v0.7.0:

1. The `hitch:` log line carries `stage_free_ms` (time spent giving back the slots of ended sets of per-frame views during the frame) and `stage_views` (how many views).
2. `LARP_STAGE_NULL=0` gives those slots back as v0.6.3 did, without making each view null. Without it the behaviour is v0.7.0's.

It is used in place of `vodka.exe` in a v0.7.0 folder (same `shader-replace` folder, same cache).
