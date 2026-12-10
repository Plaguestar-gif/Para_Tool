# Artifact authoring rules

This workspace is for authoring artifacts compatible with the original ParaTool and Ancient Mega Pack (AMP), not for developing a fork of either product.

- Treat upstream source, AMP structure, game data, schemas, serialization and encryption as read-only. Do not change application code, tests, dependencies, build configuration, or original mod data to make an artifact work.
- Deliver artifacts in the original supported `.art` format, suitable for handoff to the AMP author without custom patches or runtime dependencies. Preserve existing identifiers and references where required; verify new identifiers against actual data.
- Inspect actual source and matching game/mod data before choosing fields, syntax or supported mechanics. Never invent identifiers or claim untested mechanics work. If a requested feature requires upstream changes, stop and explain the limitation.
- Use isolated working copies and existing tooling; any auxiliary scripts must remain separate from upstream and must not be required by the recipient. Ask before committing artifacts or scripts.
- Check round-trip import/export and references using unmodified ParaTool when possible. Report build/test results separately from in-game validation. Missing BG3/AMP data is a blocker for integration checks, not evidence of success.
- Keep main unchanged. Work on ai-development or a dedicated task branch; do not merge or publish artifacts without explicit approval. This repository is public: never commit private artifacts, proprietary game/mod data, credentials or personal information.
- Read KNOWLEDGE.md for investigation leads; verify them against the actual version before relying on them.
