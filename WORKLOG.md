# Work log

## 2026-12-11 - GPT-6.3 Astra is the Codex default

Codex launches, `cdxmax` and Codex workers now default to `gpt-6.3-astra`,
the GPT-6.3 Astra model released on 2026-12-11. It is also the first Codex
sub-agent model. The `astra` alias and the new `gpt-6.3` alias resolve to
`gpt-6.3-astra`; `gpt-6` still resolves to `gpt-6-astra`, and every older
explicit model ID stays selectable. `gpt-6.3-astra` and `gpt-6.2-astra` report
the `astra` tier.

Affected areas: `crates/neomax-core/src/providers/catalog/specs.rs`, the failover and model policy tests,
`crates/neomax-core/src/providers/catalog/models.rs`,
`crates/neomax-core/src/models.rs`, the alias and launcher tests,
`AGENTS.md`, `README.md` and `docs/REFERENCE.md`. A config test that only
restated the default constants was removed.

Verification: documentation style, product surface, `cargo fmt --check`,
Clippy with `-D warnings`, `cargo test --workspace` and `git diff --check`
passed.

Remaining limits: a saved `codex` entry in the models settings file still
overrides this default on a machine where one was written.
