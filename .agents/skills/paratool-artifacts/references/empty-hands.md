# Занятость рук и комплекты оружия

Поиск по встроенным EN/RU таблицам, ванильным Stats и записям шардов в публичном снимке AMP не выявил готового условия именно для двух пустых рук. Доступные примеры проверяют отдельный слот, свойства экипированного оружия, наличие щита или тип текущей атаки. Для собственных артефактов сначала определите, какие слоты должны быть свободны и когда нужен пересчёт.

## Исходные примеры

**Код.** Ванильный `MAG_TheDueller_Rapier` выдаёт `MAG_TheDueller_ImprovedDuelist_Passive` через `PassivesMainHand`. Та читает слот дополнительной руки и добавляет два постоянных буста:

```text
data "BoostContext" "OnCreate;OnEquip"
data "BoostConditions" "IsOffHandSlotEmpty()"
data "Boosts" "ReduceCriticalAttackThreshold(1);ActionResource(ReactionActionPoint,1,0)"
```

У этой же пассивки есть отдельный `OnDamage` и `ApplyStatus(BLEEDING, ...)` с собственными условиями. Пустая рука проверяется в секции бустов. Заклинание `Target_MAG_TheDueller_BonusAttack` использует ту же проверку как `data "RequirementConditions" "IsOffHandSlotEmpty()"`.

`IsOffHandSlotEmpty(entity, rangedSlot)` берёт `context.Source` по умолчанию и проверяет `not GetItemInEquipmentSlot(...).IsValid`. Без второго аргумента это `EquipmentSlot.MeleeOffHand`, с `true` — `EquipmentSlot.RangedOffHand`. Функция выбирает один слот за вызов. Щит наследует слот ближней дополнительной руки от `_Shield`, поэтому блокирует это условие. `WPN_Torch` — Weapon с флагами `Melee;Dippable;Light;AddToHotbar;Torch` и занимает руку при экипировке в проверяемый слот. Состояние предмета в отдельном слоте, например источника света, проверками слотов оружия не охватывается.

**Код.** У `UNI_ARM_OfDefense_Gloves` пассивка `MAG_OfDefense_Gloves_Passive` задаёт `BoostContext "OnEquip;OnCreate"`, `BoostConditions "not WearingArmor(context.Source) and not HasShieldEquipped(context.Source)"`, `Boosts "AC(2)"`. Это образец проверки отсутствия щита без требования пустых рук. У `MAG_OfTheDuelist_Gloves_Passive` условие встроено в сам буст: `IF(FightingStyle_Dueling(context.Source) and IsMeleeWeaponAttack()):RollBonus(Attack, 2)`. Оно применяется к подходящему броску атаки.

**Код.** `WieldingWeapon(weaponFlags, offHand, checkBothWeaponSets, target)` выбирает руку вторым аргументом и охватывает оба комплекта при третьем аргументе `true`. Ванильная `Unarmed(entity)` проверяет `Ammunition` и `Melee` только с `offHand=false`, но с `checkBothWeaponSets=true`. Она не проверяет занятость второй руки или щит. `IsUnarmedAttack()` читает `context.HitDescription.AttackType`. Такая проверка встречается в ударных пассивках и шардах. Она отвечает на вопрос о текущей атаке.

**Код.** У технического статуса `DEFENSIVE_DUELIST_TOGGLE` действительно есть `RemoveEvents "OnEquip;OnUnequip"`, `RemoveConditions "not WieldingFinesseWeapon()"` и `OnRemoveFunctors "RemoveStatus(DEFENSIVE_DUELIST)"`. `OnApplyFunctors` и `TickFunctors` применяют вспомогательный статус при наличии реакции и фехтовального оружия. Удаление статуса по событию и обновление условного буста — разные поля. Список `StatsFunctorContext` в игровых данных содержит `OnEquip` и `OnInventoryChanged`. `OnUnequip` есть в `StatusEvent`. Универсальный список триггеров Constructor также предлагает `OnUnequip`, поэтому сверяйте допустимость значения для выбранного поля. Ванильный `WeaponThrow` подтверждает `BoostContext "OnCreate;OnInventoryChanged"` для проверки содержимого инвентаря. В `BoostMapping.TriggerEvents` ParaTool 0.7.13 значение `OnInventoryChanged` отсутствует, хотя компилятор сохраняет этот текст из модели.

## Шаблон для Constructor

**Код.** В карточке пассивки доступны `BoostContext`, `BoostConditions` и `Boosts`, а в секции событий — `StatsFunctorContext`, `Conditions` и `StatsFunctors`. `ArtifactCompiler` выводит эти поля в `PassiveData`. Для постоянных бонусов начните с ванильной схемы `OnCreate;OnEquip`. Для эффекта только при попадании проверяйте экипировку владельца в `Conditions` соответствующего события. Техническое состояние уместно, когда нужен собственный жизненный цикл или явное снятие по событию. Для проверки слотов аура не требуется.

**Проверить.** Составной вариант из существующих функций для двух слотов ближнего боя:

```text
not Item(GetItemInEquipmentSlot(EquipmentSlot.MeleeMainHand, context.Source)) and IsOffHandSlotEmpty(context.Source)
```

Если должен мешать и неактивный дальний комплект, добавьте проверку двух его слотов:

```text
and not Item(GetItemInEquipmentSlot(EquipmentSlot.RangedMainHand, context.Source)) and IsOffHandSlotEmpty(context.Source, true)
```

Это шаблон для проверки. В просмотренных игровых записях такой готовой связки нет. Constructor отображает уже заданные вложенные выражения и позволяет редактировать их текстом. Ввод всей вложенной формулы с нуля через карточку и пересчёт в игре отдельно не проверены. Для штатных оружия и щитов можно собрать более узкий вариант через простые условия `WieldingWeapon`, `IsOffHandSlotEmpty` и `HasShieldEquipped`. При проверке оружейных признаков произвольный предмет в основной руке может не совпасть с этими признаками. Расширение строгости до любых предметов и фиксированных слотов — цель прямой проверки слотов.

Проверьте итоговый Stats и BG3 при снятии последнего предмета, смене комплекта, загрузке сохранения и для оружия, щита, факела и прочих предметов. Отдельно проверьте доставку пересчёта при снятии и смене комплекта. При необходимости проверяйте `OnInventoryChanged` отдельным контролем. Оба шаблона используют штатные игровые функции, для произвольных бонусов подставляйте поддерживаемый тип `Boosts` и подходящий контекст.

Источники [CommonConditions.khn](../../../../ParaTool.Core/Resources/Schema/CommonConditions.khn) · [Khn.HardcodedConditions.lua](../../../../ParaTool.Core/Resources/Schema/Khn.HardcodedConditions.lua) · [Ванильные пассивки](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Passives.txt) · [Ванильные заклинания](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt) · [Ванильные состояния](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt) · [Constructor](../../../../ParaTool.App/Views/ConstructorView.axaml) · [ArtifactCompiler](../../../../ParaTool.Core/Artifacts/ArtifactCompiler.cs)
