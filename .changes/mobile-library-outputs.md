---
"cargo-mobile2": patch
---

Added `CargoCommand::with_crate_type`. `Target::build` now builds Android `cdylib` or Apple `staticlib` directly through `cargo rustc` instead of `cargo build`. New app templates no longer build both native libraries on desktop.
