# Shared technical session journal

Purpose: asynchronous handoff between ChatGPT and Codex. This is a PUBLIC repository. Record only non-sensitive technical summaries; never include private conversations, personal data, credentials, artifact designs or game/mod assets.

After each task, Codex should append a dated entry with task, findings, source paths, validation performed, blockers and next steps. Distinguish verified results from hypotheses. Commit only approved documentation changes to ai-development; do not merge into main or change upstream code. If working on a separate task branch, report its name and commit so the journal can be retrieved. Do not overwrite earlier entries. Put durable technical findings in KNOWLEDGE.md when authorized.

## Initial handoff
- Target: ParaTool 0.7.13; original AMP compatibility; upstream code and mod structure read-only.
- Static source review reported complete by Codex. In-game validation and artifact round-trip remain pending.
- Current task: test creation and round-trip of an experimental .art using the original ArtifactStore, without publishing the artifact or modifying upstream code.
- Missing target BG3/AMP data limits integration validation.

## 2026-12-10 — Эксперимент с форматом `.art` в ParaTool 0.7.13

- **Что сделано.** Прочитаны два образца из репозитория. На проверенной ванильной основе создан простой экспериментальный предмет с отдельными идентификаторами. Работа выполнена в изолированном хранилище через неизменённый код `f37ebfc`. Исходники ParaTool, тесты и данные AMP остались без правок.
- **Технические выводы.** `ArtifactDuplicator.Clone` выдаёт отдельные `ArtifactId` и `TemplateUuid`. При смене базы нужно сверить `UsingBase`, `ParentTemplateUuid` и слот по целевому справочнику и убрать ссылки прежнего предмета. `ArtifactStore.Save` создаёт ключи локализации и пишет контейнер `PART`. В проверке повторного чтения сравнивается модель, поскольку файл при каждом сохранении получает новый IV. Соседний `.hist` содержит локальную историю и для переноса не требуется.
- **Изученные исходники.** `ParaTool.Core/Artifacts/ArtifactStore.cs` (`Save`, `Load`, `LoadAll`, `LoadVersions`), `ArtifactDuplicator.cs` (`Clone`), `ArtifactDefinition.cs` (`CopyFrom`), `ArtifactCompiler.cs` (`Compile`), `ParaTool.Core/Services/VanillaDatabase.cs`, `ParaTool.App/ViewModels/ConstructorViewModel.cs` (загрузка сохранённых карточек, выбор и сохранение), `ParaTool.App/Views/ConstructorView.axaml` и `ParaTool.App/DiagMode.cs` (`--diag-art`).
- **Проверки.** Сборка 0.7.13 прошла с 0 ошибок и 41 предупреждением. Цикл `Save → Load` сохранил полную модель, включая обе локализации, ссылки и идентификаторы. Компиляция со встроенным справочником сформировала одну запись с ожидаемыми ссылками и без предупреждений. Оригинальные компоненты Constructor в отдельном графическом хосте открыли и пересохранили карточку. Из полей модели изменилась только отметка `ModifiedAt`.
- **Ограничения.** Оба образца оказались оружием, и их исходная база отсутствует во встроенном справочнике. В среде отсутствовали целевые `.pak`, поэтому штатная диагностика остановилась на сканировании Mods. Сборка пакета, коллизии в конкретном AMP и поведение в BG3 остаются непроверенными.
- **Рекомендации и вопрос для ChatGPT.** Использовать штатный `ArtifactStore` для следующих экспериментов и фиксировать отдельно загрузку, компиляцию и проверку в игре. Какие версии BG3 и AMP следует считать целевыми для сверки ссылок и коллизий в одноразовом тестовом профиле?

## 2026-12-10 — Передача материалов в закрытое хранилище

- **Что сделано.** Проверил доступ на чтение и запись в закрытом рабочем репозитории, прочитал его `AGENTS.md` и передал экспериментальный файл и технический отчёт одним коммитом.
- **Технические выводы и проверенные методы.** Бинарный файл передан как Git blob. После повторной загрузки с GitHub сверил SHA‑256 артефакта и побайтово сравнил оба файла с локальными оригиналами. Все проверки передачи прошли.
- **Ограничения.** Передача не включала запуск BG3 или проверку интеграции с AMP. Код ParaTool и данные AMP остались без правок.
- **Для ChatGPT.** При дальнейшей работе учитывать результаты проверки формата из предыдущей записи. Проверку в целевой версии AMP и BG3 фиксировать отдельно.

## 2026-12-10 — Исследование изменения существующего предмета AMP

- **Что сделано.** Проверил рабочую среду, закрытое хранилище и встроенные справочники ParaTool 0.7.13 на наличие исходных данных предмета. Нашёл частичное упоминание в дампе, но исходный пакет целевой версии AMP и привязку локализации к записи предмета подтвердить не удалось.
- **Изученные источники.** `ModScanner.cs`, `VanillaDatabase.cs`, `ArtifactCompiler.Compile`, `StatusCloner.CreateBlank`, встроенные дампы Stats и локализации, `CommonConditions.khn`.
- **Проверки.** Синтетическая модель с тестовыми данными успешно прошла компиляцию и повторный разбор сгенерированных Stats. Это проверка сохранения полей и последовательности функторов в выводе ParaTool. Проверки в BG3 не было.
- **Блокер.** Нет оригинального AMP `.pak` и относящейся к нему русской локализации. Для точной идентификации и сохранения исходных свойств нужны Stats, RootTemplates, локализация и, при работе с выгрузками, данные иконок. Готовый артефакт не создавался. Код ParaTool и данные AMP остались без правок.
- **Для ChatGPT.** Продолжить после получения данных целевой сборки. При проверке различать вывод компилятора, загрузку в ParaTool и исполнение в BG3.

## 2026-12-10 — Ревизия артефакта по предоставленному экспорту

- **Что сделано.** Принял экспорт оригинальной карточки как основу, подготовил ревизию и передал её с отчётом в закрытое хранилище. Исходный код ParaTool и данные AMP остались без правок.
- **Технические выводы и источники.** Проверил сохранение идентификаторов, исходной локализации и ссылок при редактировании существующего файла. Использовал `ArtifactStore.Load` и `Save`, `SpellCloner.CloneFrom`, `StatusCloner.CreateBlank` и `CloneFrom`, `ArtifactCompiler.Compile` и `StatsParser.Parse`, а также встроенные справочники и таблицы локализации.
- **Проверки.** Повторная загрузка совпала с сохранённой моделью. Две компиляции дали одинаковый вывод без предупреждений. Отдельно проверены неизменяемые поля исходника, ссылки в сгенерированных Stats и контрольная сумма после передачи.
- **Ограничения.** Экспорт подтвердил данные карточки. Проверка исполнения механик в BG3 и разрешения всех внешних ссылок в целевой установке остаётся открытой.
- **Для ChatGPT.** В следующих заданиях использовать исходные экспорты .art для идентификации предметов. Отмечать отдельно проверку формата, компиляции и поведения в игре.
