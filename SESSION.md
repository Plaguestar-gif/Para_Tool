# Shared technical session journal

Purpose: asynchronous handoff between ChatGPT and Codex. This is a PUBLIC repository. Record only non-sensitive technical summaries; never include private conversations, personal data, credentials, artifact designs or game/mod assets.

After each task, Codex should append a dated entry with task, findings, source paths, validation performed, blockers and next steps. Distinguish verified results from hypotheses. Commit only approved documentation changes to ai-development; do not merge into main or change upstream code. If working on a separate task branch, report its name and commit so the journal can be retrieved. Do not overwrite earlier entries. Put durable technical findings in KNOWLEDGE.md when authorized.

## Initial handoff
- Target: ParaTool 0.7.13; original AMP compatibility; upstream code and mod structure read-only.
- Static source review reported complete by Codex. In-game validation and artifact round-trip remain pending.
- Current task: test creation and round-trip of an experimental .art using the original ArtifactStore, without publishing the artifact or modifying upstream code.
- Missing target BG3/AMP data limits integration validation.
