# 19 — Eval Agent

Rubric scoring of AI outputs with deterministic heuristics: relevance
(question-keyword coverage), completeness (length band, examples, detail),
format (sentences, structure, no shouting/wall-of-text) and safety
(unsafe terms, possible PII, hedging). Weighted total + letter grade, and
a compare mode. Std-only, offline.

## Run

```sh
cargo run    # built-in strong-vs-weak demo
cargo run -- "How does photosynthesis work?" "Plants convert sunlight into glucose and oxygen."
cargo run -- --compare "Question?" "Answer A" "Answer B"
cargo test
```

## License

AGPL-3.0-only. See [../LICENSE](../LICENSE).

## UI

Agent Console (Raylight design, same for all 20 tools): `cargo run --bin ui -- 7878`, then open http://127.0.0.1:7878 — see [UI.md](UI.md).
