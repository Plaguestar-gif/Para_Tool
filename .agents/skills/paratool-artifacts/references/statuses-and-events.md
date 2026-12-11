# Игровые и технические состояния

## Игровое состояние

**Игра.** Добавление `SG_Condition` к локальному отрицательному BOOST подтвердило реакцию проверенной экипировки AMP. **Код.** В [amp_conditions.khn](../../../../ParaTool.Core/Resources/Schema/amp_conditions.khn) `IsGameplayStatus()` проверяет список ID и группы, включая `SG_Condition`. `ManagedStatusEffectType` в этой проверке не участвует и не является прямым полем карточки `StatusDefinition` в 0.7.13. Ванильный `BLEEDING` и классификация основного `MAG_THUNDER_REVERBERATION` в снимке AMP дают примеры `SG_Condition`.

Шаблон локального игрового состояния в скомпилированных Stats. Замените `EXAMPLE_*` на ID вашей карточки.

```text
new entry "EXAMPLE_CONDITION"
type "StatusData"
data "StatusType" "BOOST"
data "StackId" "EXAMPLE_CONDITION"
data "StackType" "Overwrite"
data "StatusGroups" "SG_Condition"
```

Задайте имя, описание и фактический эффект в карточке. Добавляйте специальную группу только при необходимости. Уже общая `SG_Condition` участвует в групповых иммунитетах, снятии и фильтрах. Обновление стека и первое наложение проверяйте с одной и той же экипировкой отдельно.

## Скрытое состояние

**Код.** Отдельный локальный BOOST без наследования, с собственным StackId, `Overwrite`, без StatusGroups и лишних эффектов. Вызов из пассивки может применить его на 0 ходов, чтобы исполнить `OnApplyFunctors`. В карточке флаги `DisableOverhead;DisableCombatlog;DisablePortraitIndicator` задают скрытие состояния. Если оно служит источником видимого спасброска, добавьте локализованное `DisplayName` как в [шаблоне испытания](hits-and-saves.md).

**Игра.** Именованный безгрупповой посредник в таком контексте подтверждён с видимым спасброском и без лишних реакций проверенной экипировки. **Проверить.** Скрытие, длительность 0 и отсутствие группы не гарантируют отсутствия событий. Ванильный `MAG_THUNDER_REVERBERATION_DURATION_TECHNICAL` — скрытая запись, которую явно слушают через `OnStatusApplied;OnStatusRemoved`. `StatusDoesNotInvokeOnStatusApply()` проверяет конечный список ID и действует только в условиях пассивок, которые его вызывают.

Различайте `OnStatusApply` у экипировки, реагирующей на применение состояния, и `OnStatusApplied` у реакций на стороне получателя. Смотрите ID события, `context.Source`, `context.Target` и фильтры конкретной пассивки. Для теста изоляции используйте успешный спасбросок, при котором работает только посредник. Затем сравните с провалом и реальным игровым состоянием. Новые слушатели и правила подсчёта требуют отдельной проверки.

Источники: [ванильные состояния](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt), [ванильные пассивки](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Passives.txt), [снимок переопределений AMP](../../../../ParaTool.Core/Resources/Vanilla/AMP_Overrides.txt), [CommonConditions.khn](../../../../ParaTool.Core/Resources/Schema/CommonConditions.khn).
