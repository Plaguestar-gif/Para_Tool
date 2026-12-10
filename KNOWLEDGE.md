# ParaTool artifact research notes

These are working notes from earlier experiments, not a verified specification of the current checkout. Recheck each claim against the target ParaTool version (previous work used 0.7.13) and AMP/game data.

- Constructor workflow includes artifact editing and separate spell, passive and status definitions. Earlier work used `.art` files and observed adjacent `.hist` history files.
- Earlier experiments treated `.art` as an encrypted container. Use the original reader/writer and preserve its structure; verify round-trip compatibility before delivery.
- Earlier experiments indicated separate `passives` and `statuses` collections. An `ApplyStatus` reference needs a matching definition in the artifact or an existing game/mod definition.
- Investigate `StatusCloner.CreateBlank()` as a possible supported path to custom statuses. Prior examples used BOOST, `AC(-2)`, `statusGroups`, `stackId`, and `stackType`; confirm valid values and stacking behavior in source and game data.
- For OnDamage passives, do not add `Self(context.Source)` without evidence. Prior research suggested vanilla patterns using `Character() and Enemy()`; verify ownership, context and target semantics against actual examples.
- For custom spells, verify action costs, targeting, projectile count, radius, localization, icons, and all referenced definitions. Do not assume a multi-target mechanic exists merely because a field is editable.
- Keep game validation separate from schema/serialization checks. No game or AMP integration test is established by the earlier cloud setup report: it reported 515 passing tests and 7 skipped due to missing data, and GUI startup only.

Do not store private artifact designs or copyrighted game/mod assets in this public repository. Record new findings only with source paths/version and validation status.
