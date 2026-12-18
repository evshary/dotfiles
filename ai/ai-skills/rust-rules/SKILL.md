---
name: rust-rules
description: Rules for working on Rust projects. Use whenever creating or modifying `.rs` files, to format them with the required rustfmt command.
---

# Rust Rules

When working on a Rust project:

- Format files with `rustfmt +nightly --config "unstable_features=true,imports_granularity=Crate,group_imports=StdExternalCrate,skip_children=true" $(git ls-files '*.rs')`.
