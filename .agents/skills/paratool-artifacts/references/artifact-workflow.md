# Работа с файлами .art

## Создание и исследование

1. Зафиксируйте версию исходного ParaTool и используемый снимок BG3/AMP. Получите подтверждённый исходный `.art`. Запишите хеш входа и откройте его штатным `ArtifactStore.Load(id)` или `LoadAll()`. У отдельного помощника задайте `PARATOOL_STORAGE_DIR` на временный каталог с подкаталогом `Artifacts`. Оригинал и выход держите в разных хранилищах.
2. Для ревизии сохраните `ArtifactId`, `StatId`, `TemplateUuid`, `ParentTemplateUuid`, настройки лута и `PatchEnabled` из рабочей основы, если задание их не меняет. Для самостоятельной копии выделите собственные ID и проверьте наследование от известного предмета. Альтернативы с общим ID импортируйте по одной. Отдельно проверьте `AddToLoot` и фактический канал получения.
3. В Constructor отредактируйте нужные карточки. Для временного помощника используйте `ArtifactDefinition`, `StatusCloner.CreateBlank`, `ArtifactStore` и `ArtifactCompiler` из исходной версии. `UsingBase` наследует поля, а `EditOriginal` может затронуть все места применения. Проверьте разрешённое наследование, явные пустые поля в экспорте и пересылку локальных ссылок. Донор читайте и компилируйте без сохранения.
4. Проверьте внешний родительский StatId, шаблон, ванильные статусы и локальные ссылки по точным данным. Если доступных записей не хватает, запишите конкретные отсутствующие ID и необходимый формат из источника. Предупреждения компилятора покрывают только часть ссылок.

## Сохранение и проверка

**Код.** [ArtifactStore.cs](../../../../ParaTool.Core/Artifacts/ArtifactStore.cs) записывает штатный зашифрованный формат и обновляет `ModifiedAt`. [ArtifactCompiler.cs](../../../../ParaTool.Core/Artifacts/ArtifactCompiler.cs) нормализует модель по мере компиляции и выдаёт Stats, локализацию, данные шаблона и предупреждения. Сравнивайте чтение с состоянием непосредственно после Save. Для сравнительных компиляций загружайте модель заново.

Шаблон действий во временном помощнике на C# (переменные `draft`, `resolver` и `outDir` задаются по задаче):

```csharp
Environment.SetEnvironmentVariable("PARATOOL_STORAGE_DIR", Path.GetFullPath(outDir));
ArtifactStore.Save(draft);
var loaded = ArtifactStore.Load(draft.ArtifactId)
    ?? throw new InvalidOperationException("Saved .art did not reload");
// Compare loaded model to the saved draft before calling Compile.
var first = ArtifactCompiler.Compile(loaded, resolver: resolver);
var fresh = ArtifactStore.Load(draft.ArtifactId)
    ?? throw new InvalidOperationException("Saved .art did not reload");
var second = ArtifactCompiler.Compile(fresh, resolver: resolver);
// Compare generated Stats, localization, template, icons and warnings.
```

- Сравните полную модель после Load с сохранённой моделью, прежнюю и новую модель с учётом `ModifiedAt`, а затем точный дифф Stats и локализации. Если добавлялись записи, проверьте их ссылки, новые handles и отсутствие неожиданных правок исходных свойств.
- Две компиляции со свежими загрузками должны совпадать. Обоснуйте каждое предупреждение. Сверьте исходный хеш и SHA-256 опубликованного файла. В отчёте перечислите отдельно статическую валидацию и игровой тест. Для игры фиксируйте версию, ветки и наблюдателя по имеющимся данным.
- Для продвижения уже испытанной версии в финал скопируйте исходные байты или переиспользуйте один Git blob. Сверьте SHA-256 обоих путей. Сохраните прежний финал в истории или в архивной папке. Такой перенос не требует нового вызова `Save`.

Источники: [ArtifactDefinition.cs](../../../../ParaTool.Core/Artifacts/ArtifactDefinition.cs), [StatusCloner.cs](../../../../ParaTool.Core/Artifacts/StatusCloner.cs), [пакетирование](../../../../ParaTool.Core/Patching/AmpPatcher.cs). Шаблон не предполагает хранение вспомогательного кода в upstream.

## Многопозиционные заклинания Target

**Код.** Ванильные `Target_AnimateDead_Ghoul_6` и `Target_AnimateDead_FlyingGhoul_6` задают `AmountOfTargets` и вызывают `GROUND:Summon`. `Target_CursedTome_WakeTheDead` содержит пример с проверкой `CanStand` без требования трупа. В записях ИИ отдельно встречаются `AreaRadius` и `MaximumTargets`. При переносе сравнивайте унаследованные `TargetConditions`, `SpellFlags`, `SpellProperties` и все аргументы `Summon`.

В ParaTool 0.7.13 `SpellDefinition.ExtraData["AmountOfTargets"]` переживает Save/Load и выводится в SpellData. `Requirements`, `Cooldown` и `UseCosts` доступны как отдельные поля. У локальной копии проверьте отдельное имя Stats и фактический `UnlockSpell` в выводе. [Ванильные заклинания](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt) · [Модель карточки](../../../../ParaTool.Core/Artifacts/ArtifactDefinition.cs) · [Компилятор](../../../../ParaTool.Core/Artifacts/ArtifactCompiler.cs)

**Проверить.** Для нового существа подтвердите выбор указанного числа позиций, эффекты в каждой точке, возможность одновременного существования призывов с одним UUID и поведение `StackId` при повторном призыве. Вариант `Target_Flock_Raven` показывает раздельные ключи стека в отдельных событиях каста. Его перенос требует проверки событий анимации и назначения функторов позициям.

**Игра · 2026-12-11.** Пользователь подтвердил ручной выбор трёх отдельных позиций и одновременное создание трёх Grasping Vine одним заклинанием. В испытанном SpellData работали `AmountOfTargets=3` и `GROUND:Summon` с общим ключом стека для одной группы. Применение той же схемы к другому RootTemplate требует отдельной проверки управления, умений и времени жизни существ.

**Код.** Для уборки конкретного призыва можно передать ему локальный статус аргументом `Summon`. Ванильный `KNOCKED_OUT_SUMMON_DISMISS` показывает `Unsummon()` из `OnRemoveFunctors`. Отдельные ванильные статусы используют `RemoveEvents=OnCombatEnded`. Их комбинирование требует игрового теста доставки события каждому существу. При ручном удалении ванильный `UNSUMMON_ABLE` выдаёт `Shout_Dismiss_Self`. Поверхность, созданная отдельным `CreateSurface`, имеет свой срок и требует отдельной проверки. [Статусы](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt) · [Заклинания](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt)

**Игра · 2026-12-11.** В отдельном прогоне пользователь подтвердил призыв Shadow Creeper и автоматическое удаление после боя у экземпляров с локальным статусом, снимаемым по `OnCombatEnded` и вызывающим `Unsummon()`. Подтверждение относится к испытанным призывам и бою.

**Код.** Для выдаваемой призыву событийной пассивки проверьте, что предикат в `Conditions` смотрит на маркер именно у `context.Source`. При штатной компиляции наличие такой карточки в `PassivesOnEquip` не подтверждает её игровую активацию владельцем предмета. Для ступенчатого эффекта, перенесённого с другой экипировки, проверяйте совместно ID записей, `StackType`, `StackId` и приоритеты. Общий стек ограничивает наложение, а распознавание ступени для повышения зависит от предикатов каждой записи.
