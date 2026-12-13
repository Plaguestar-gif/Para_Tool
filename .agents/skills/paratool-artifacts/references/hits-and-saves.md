# Оружейные попадания и испытания

## Фильтр фактически нанесённого урона

**Код.** В [CommonConditions.khn](../../../../ParaTool.Core/Resources/Schema/CommonConditions.khn) `IsHit()` проверяет `DamageFlags.Hit`. `IsMeleeWeaponAttack()` проверяет тип оружейной атаки ближнего боя, включая дополнительную руку. Он не охватывает безоружные и заклинательные атаки. `HasDamageDoneForType(DamageType.X)` проверяет `context.HitDescription.GetDamageDoneForType(X) > 0`. Сокращения `IsDamageTypeSlashing()`, `IsDamageTypeBludgeoning()` и `IsDamageTypePiercing()` в этой схеме также проверяют положительный фактический урон.

```text
data "StatsFunctorContext" "OnDamage"
data "Conditions" "Character(context.Target) and IsHit() and IsMeleeWeaponAttack() and HasDamageDoneForType(DamageType.Piercing)"
data "StatsFunctors" "ApplyStatus(EXAMPLE_SAVE_RELAY,100,0)"
```

Выбирайте тип урона и цель по заданию. Если нужен враждебный персонаж, проверьте `Enemy()` и его модель контекста. Если нужно конкретное оружие, смотрите `AttackedWithPassiveSourceWeapon()` и ванильный `MAG_BG_OfAges_Flail_Passive`. Для проверки состава фактического урона не используйте только исходный тип оружия. Смешанный урон может удовлетворять нескольким фильтрам, если присутствуют положительные компоненты каждого типа. Отдельно проверьте промах, дальнюю атаку, подходящую атаку и вторичный урон. Один вызов в Stats сам по себе не доказывает ровно одно событие OnDamage.

## Именованный посредник для видимого испытания

**Игра.** Подтверждён шаблон, в котором подходящее событие применяет именованный скрытый статус, а его `OnApplyFunctors` вызывает видимое испытание. **Код.** По `ManeuverSaveDC()` КС равна `8 + context.Source.ProficiencyBonus + max(GetModifier(context.Source.Strength), GetModifier(context.Source.Dexterity))`. Пятый аргумент `SavingThrow` позволяет явно указать участника броска. У функции КС нет требования о классе в исходном выражении. В новом контексте проверьте, чьи характеристики получил `context.Source`.

Шаблон полей локальной карточки посредника со своим именем, Duration 0 при применении и пустыми группами. `EXAMPLE_CONDITION` должен быть определённым локальным или проверенным внешним статусом.

```text
data "StatusType" "BOOST"
data "StackId" "EXAMPLE_SAVE_RELAY"
data "StackType" "Overwrite"
data "StatusPropertyFlags" "DisableOverhead;DisableCombatlog;DisablePortraitIndicator"
data "OnApplyFunctors" "IF(not SavingThrow(Ability.Constitution,ManeuverSaveDC(),false,false,context.Target)):ApplyStatus(EXAMPLE_CONDITION,100,1)"
```

Задайте `DisplayName` на EN/RU с именем пассивки и собственным handle. Разместите определение `EXAMPLE_SAVE_RELAY` в том же артефакте. Оставьте выход для успешного броска пустым, если эффект предусмотрен только на провал. Если особая ветка задумана без испытания, проверяйте её до вызова посредника. Используйте один вызов в одной точке нужной ветки.

Ванильные `MAG_SHA_SELUNE_BLESSING_MOONMOTE_ENEMY_FIRST_APPLY` и `MAG_LATHANDERS_LIGHT_BLIND_AURA_TARGET_FIRST_APPLY` сочетают OnApplyFunctors, имя прямо или через наследование и скрывающие флаги. Динамическая КС показана в ванильных записях боевых манёвров, таких как `Target_DisarmingAttack`; их заклинательная цепочка отличается от пассивки OnDamage.

**Проверить.** Смена подписи в журнале может происходить при одной точке вызова. Конкретное правило выбора подписи, атрибуция источника при смене контекста, число фактических бросков, влияние повторного наложения и другие подписчики движка требуют теста. Разворачивайте бросок в журнале и сверяйте цель, число результатов, КС и имя при успехе, провале, продлении и срабатывании особого эффекта.

Источники: [CommonConditions.khn](../../../../ParaTool.Core/Resources/Schema/CommonConditions.khn), [сигнатура SavingThrow](../../../../ParaTool.Core/Resources/Schema/Khn.HardcodedConditions.lua), [ванильные состояния](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt), [ванильные пассивки](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Passives.txt).

## Результат броска для других пассивок

**Игра.** Шаблон именованного посредника повторно подтверждён на другом предмете: видимый бросок сохранился и лишних реакций проверенной экипировки не наблюдалось. Отдельный слушатель результата в OnAttack при этом может не сработать даже при видимом успешном броске.

**Код.** `IsSavingThrow()` проверяет текст текущего SpellRoll, условий функторов или флаг `DamageFlags.SavingThrow`. `IsLastConditionRollSuccess(ConditionRollType.ConditionSavingThrow)` читает последний бросок из `context.HitDescription` текущего события, сравнивает Total с Difficulty и возвращает false при ошибке чтения. Ванильные `MAG_Psychic_MentalFatigue_Ring_Passive` и `MAG_Psychic_MentalFatigue_Cape_Passive` показывают использование этих данных в OnAttack и OnAttacked. `OnPostRoll` относится к InterruptData и читает другой контекст. В списке StatsFunctorContext нет универсального OnSavingThrow.

**Проверить.** Запись в журнале и локальный ConditionResult не доказывают доступность броска другому слушателю. Если слушатель молчит, отдельно проверить факт доставки его события, источник и цель, наличие результата и распознавание испытания. Для контроля сравнить исходный SpellRoll, манёвр с броском в SpellSuccess и статус с OnApplyRoll. Переход на OnDamage также требует контрольного испытания без урона. Внешний нативный код SavingThrow не входит в этот снимок.

## Контроль отдельного действия с тем же SpellRoll

**Код.** `Projectile_Fireball` делает спасбросок в SpellRoll напрямую. `Target_GlyphOfWarding_*` создаёт ловушку через Summon, затем отдельная `Projectile_GlyphOfWarding_*_Trap` делает бросок в своём SpellRoll. Получение КС через `GetSummoner(context.Source)` не доказывает, что событие детонации доставляется экипировке заклинателя. У `Target_DisarmingAttack` и `Target_TripAttack` SpellRoll выполняет оружейную атаку, а спасбросок вызывается в SpellSuccess после попадания.

**Игра.** В проверке слушателя OnAttack прямые Hold Person, Fireball и Toll the Dead дали ожидаемую реакцию. Glyph of Warding и дополнительные броски манёвров её не дали. Наличия SavingThrow в SpellRoll недостаточно, если его обрабатывает отдельное действие. Атрибуция и доступность результата в конкретном HitDescription требуют проверки.

**Диагностика.** Для каждого OnAttack, OnDamage и OnCastResolved можно добавить четыре наблюдателя: пустое условие, IsSavingThrow(), IsLastConditionRollSuccess(ConditionRollType.ConditionSavingThrow) и оба условия вместе. Результат отмечается именованным временным статусом на SELF без игровых эффектов. Такая модель прошла сохранение и компиляцию, вывод маркеров в BG3 пока не подтверждён. Сначала проверить прямой положительный контроль и попадание без испытания. Отсутствие маркера успешности не различает провал и отсутствие записи, а перезаписываемый маркер не считает вызовы. Для ловушки разграничить постановку и детонацию.

## Связанные механизмы

[События Cast и независимые атаки](spell-donors.md) · [OnCastHit, прерывания и AdjustRoll после броска](interrupts.md). Пример OnPostRoll относится к InterruptData. Он не подтверждает доступ к результату испытания из обычной пассивки.

## Перенос проверенного испытания между редкостями

**Игра · 13 декабря 2026.** Пользователь утвердил все три редкости. Упрощённая версия сохранила работу одной ветви с именованным посредником. При таком переносе сохраните вместе предикат фактического урона, контекст, ссылку ApplyStatus с длительностью 0, имя посредника и выражение OnApplyFunctors. Локализуйте ID, StackId и собственные ключи текста. Не переносите остальные ветви общего описания и их обработчики. Проверьте совместную компиляцию всех редкостей.

**Код.** В описании ссылка `[tip=SavingThrow]` поясняет испытание, `[status=AMP_MANEUVER_SAVE_DC]` ссылается на справочный статус установленного AMP. Расчёт выполняет `ManeuverSaveDC()` в условии испытания. При исправлении только формулировки сверяйте XML отдельно и требуйте побайтового равенства Stats. При окончательной приёмке переносите уже проверенные байты и сравнивайте SHA-256 каждой редкости.
