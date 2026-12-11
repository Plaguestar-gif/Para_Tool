# Artifact authoring rules

This repository supports artifact authoring for the original ParaTool and Ancient Mega Pack (AMP). Keep upstream application code, tests, dependencies, schemas, serialization and original AMP data read-only. Work on `ai-development` or a dedicated branch. Keep public `main` unchanged.

For ParaTool tasks, start with [KNOWLEDGE.md](KNOWLEDGE.md) and the [paratool-artifacts skill](.agents/skills/paratool-artifacts/SKILL.md). Load only the linked references needed for the current mechanics. Reuse confirmed patterns. Reopen a question when the target version, event context, dependencies or game evidence changes.

Use original item IDs and inheritance when revising an item. Verify dependencies and generated Stats against the matching data. Keep temporary tooling outside upstream code. Distinguish a successful ArtifactStore round trip and compile from behavior observed in BG3. See the skill for the workflow.

Keep artifacts, donor exports, private AMP records and item designs in the private workspace. Put only general, sanitized findings here. After each completed task, append to [SESSION.md](SESSION.md) without deleting earlier entries and update the relevant reference when there is new evidence or a failed approach worth retaining. Keep detailed project evidence in the private reports. Commit authorized artifacts and documentation only to their intended repositories.
