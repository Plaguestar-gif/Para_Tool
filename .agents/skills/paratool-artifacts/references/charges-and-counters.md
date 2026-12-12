# Заряды, счётчики и временная выдача действий

## Как определить, где хранится число

**BG3.** Сравните StackId, StackType, StackPriority, TickType, StatusPropertyFlags и переходы. Число в ID, длительность и единицы ActionResource независимы. [Пример расходования ресурса в реакции](interrupts.md).

| Носитель | Как меняется | Что проверять при переносе |
|---|---|---|
| ID состояния | OnRemoveFunctors переводит в другую запись | Каждое звено, общая группа, приоритет, снятие и повторное наложение |
| Замороженная длительность | Additive накапливает, FreezeDuration останавливает отсчёт, MultiplyEffectsByDuration масштабирует эффект | Причину снятия и минимальную длительность |
| Обычная длительность | Тики в установленный момент | Момент наложения и первый тик, см. [длительность и урон](duration-and-damage.md) |

**BG3.** [BHAALS_BOON_SLAYER](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L2723) даёт AC(1) с тремя свойствами второй строки. OnAttacked и OnStatusRemoved проверяют `IsMiss() or (not HasStatus('SLAYER_PLAYER') or not HasStatus('SLAYER_PLAYER_10'))`. При `RemoveCause(StatusRemoveCause.Condition)` накладывается `Target.BHAALS_BOON_SLAYER` с `BHAALS_BOON_SLAYER.Duration-1`. Условие с двумя отрицаниями через OR истинно уже при отсутствии одной из форм. Для собственного эффекта явно задайте подходящую логику и проверьте последний заряд.

## Открыть способность после пяти попаданий

**BG3.** [LOW_ORIN_DEATHBRINGER_COUNTER_0](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20847) скрыт, [1](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20858) → [2](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20872) → [3](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20880) → [4](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20888) видимы. Один StackId LOW_ORIN_DEATHBRINGER_COUNTER. Условие снятия на `OnAttack` — `not IsMiss() and HasSpellFlag(SpellFlags.Harmful)`. Нет требования положительного урона. При снятии следующий номер выдаётся на -1. Пятый переход даёт [LOW_ORIN_DEATHBRINGER_ACTIVE](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20830) на 2 с EndTurn, SG_Rage и `UnlockSpell(Target_LOW_DeathbringerAssault_Orin)`. Участники содержат Tag(AI_USEITEM_A).

**BG3.** У активного статуса есть DynamicAnimationTag. Его снятие на OnAttack проверяет точный SpellId и HasLastAttackTriggered(). OnRemoveFunctors заново выдаёт нулевой статус. У [самого действия](spell-donors.md) нет требования этой цепочки. Прямая выдача сама по себе не даёт динамический тег состояния.

**Игра · уточнение пользователя.** Отсутствие выдачи `DynamicAnimationTag` (`b6aa23c3-c96d-42d5-8ffa-8d441d18faa7`) не помешало воспроизведению обоих [вариантов движения](spell-donors.md#выбор-анимации-при-смене-оружия) на проверенных персонажах. Возможное влияние на другие движения не проверялось.

**Проверить.** При переносе полной цепочки задайте начальную выдачу, остановку при снятии вещи, обработку истечения и смены формы. При замене ID действия измените и условие сброса. У переходов без RemoveCause отдельно проверьте принудительное удаление, перезапись и обновление. Для серии попаданий проверьте число OnAttack, включая промахи.

## Неудержимость с поглощением урона

**BG3.** Ванильные BOOST с общим StackId `DEATHSHEAD_UNSTOPPABLE`, StackType Overwrite и StackPriority N. Для выдачи нужен **полный ID с номером**. Все ступени со второй наследуют первую.

| Ступень и источник | Следующий статус на снятии |
|---|---|
| [DEATHSHEAD_UNSTOPPABLE_1](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6324) | нет |
| [DEATHSHEAD_UNSTOPPABLE_2](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6367) | DEATHSHEAD_UNSTOPPABLE_1 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_3](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6376) | DEATHSHEAD_UNSTOPPABLE_2 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_4](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6385) | DEATHSHEAD_UNSTOPPABLE_3 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_5](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6394) | DEATHSHEAD_UNSTOPPABLE_4 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_6](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6403) | DEATHSHEAD_UNSTOPPABLE_5 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_7](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6412) | DEATHSHEAD_UNSTOPPABLE_6 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_8](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6421) | DEATHSHEAD_UNSTOPPABLE_7 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_9](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6430) | DEATHSHEAD_UNSTOPPABLE_8 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_10](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6340) | DEATHSHEAD_UNSTOPPABLE_9 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_11](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6349) | DEATHSHEAD_UNSTOPPABLE_10 на -1 |
| [DEATHSHEAD_UNSTOPPABLE_12](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L6358) | DEATHSHEAD_UNSTOPPABLE_11 на -1 |

**BG3.** Пример из третьей ступени после наследования

```text
Boosts = IF(HasStatus('DEATHSHEAD_UNSTOPPABLE_3',context.Source)):DamageReduction(All, Threshold, 1000);Attribute(Grounded);
RemoveEvents = OnDamage
OnRemoveFunctors = ApplyStatus(DEATHSHEAD_UNSTOPPABLE_2,100,-1)
```

Условие сверяет собственный ID ступени. Есть побочное свойство Grounded. В описании задан параметр 1. Значение 1000 передано режиму Threshold. В записи нет формулы вычитания 999, жёсткого присваивания HP или вызова сценария босса. **Внешнее наблюдение** [BG3 Wiki](https://bg3.wiki/wiki/Unstoppable#Notes) описывает итоговый урон 1 в штатных случаях. Поведение движка на границе порога, для сложных пакетов и разных целей нельзя вывести только из текста Boosts.

**BG3.** `ApplyStatus(DEATHSHEAD_UNSTOPPABLE_3,100,-1)` выдаёт три ступени без штатного истечения. Положительная длительность ограничивает текущую ступень. У следующей снова -1. Снятие OnDamage без явного фильтра и без проверки причины в OnRemoveFunctors. Нельзя считать истечение, снятие вещи или RemoveStatus гарантированной очисткой всех ступеней. Повторное наложение _3 не означает прибавку трёх.

**BG3.** [Target_LOW_BhaalTemple_OrinBuff](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L49956) и [Target_LOW_BhaalTemple_OrinBuff_Hardcore](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L49983) дают [LOW_ORIN_BHAALBUFF](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20809) и [LOW_ORIN_BHAALBUFF_HARDCORE](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L20816). Они наследуют _7 и _12, очищают два эффекта и оставляют проверку базового имени. [Описан полный урон первого удара](https://bg3.wiki/wiki/Boon_of_the_Unstoppable#Bugs). Объяснение через несовпадение ID правдоподобно, требует сравнения с чистой ступенью. Выбор сложности и восстановление ритуалом находятся вне самих двенадцати записей. [BHAALCULTISTS_DEATHSHEAD_HARD](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L2704) и [LOW_BLOOMRIDGEPARK_DISGUISEDCULTIST_TECHNICAL](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L18481) непосредственно дают _3. Приоритетный донор для персонажа — чистая ступень.

**BG3.** [UNSTOPPABLE](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L40888) даёт сопротивления списку типов, снимается при OnDamage и TotalDamageDoneGreaterThan(0). [UNSTOPPABLE_OWNER](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt#L40902) каждый EndTurn выдаёт его на 1, [Shout_Unstoppable](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L30191) сразу выдаёт защиту на 1 и владельца на 10. Это другая механика.

## Получение и восстановление

- **Компиляция.** Удалось вывести StatusOnEquip с _3 и отдельную скрытую PassiveData с `StatsFunctorContext "OnCombatStarted"` и `StatsFunctors "ApplyStatus(DEATHSHEAD_UNSTOPPABLE_3,100,-1)"`. Для первого опыта предпочтителен однократный старт боя. При StatusOnEquip проверьте автоматическое возвращение верхней ступени. Для пополнения раз в раунд отдельно испытайте OnRound, включая приоритет уже активной ступени.
- **BG3.** [MurderHungry](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Passives.txt#L10657) слушает OnDamage, `HasHPLessThan(1) and Character()`. Проверки источника идут вниз от _6→_7 до _1→_2, затем безусловная выдача SELF _1. Учитывайте порядок и приоритеты. [Внешнее наблюдение](https://bg3.wiki/wiki/Murder_Hungry) о потере формы вместо смерти цели проверять отдельно.
- **Компиляция.** У копии _3 изменилось собственное имя в HasStatus, сохранились ванильные StackId и переход на _2. Для полностью изолированной цепочки нужны все нужные ступени, новый StackId и проверка каждого перехода. Клонирование одной верхушки не изолирует семейство. Если потребуется собственное расписание, начните с локального контроллера выдачи оригинала.
- **Проверить в игре.** Сравните из одного сохранения простой урон, два типа одной атаки, независимый дополнительный источник, несколько снарядов, отдельные тики периодического урона, сопротивление, иммунитет и нулевой итог. Для каждого выпишите HP до/после, ID до/после, источник, броски и строки журнала. По Wiki обычные добавки часто делят заряд, отдельные попадания могут его расходовать по одному. Отдельно проверьте скрытую атаку, масло и Cull the Weak. Число цветов урона или строк журнала не задаёт число событий OnDamage. Действие IgnoreOnDamage и порядка обработки урона в этом сочетании не установлено.
- **Игра · ранее.** Для [дикой формы](wild-shape-passives.md) проверена доставка обработчиков через носитель. **Компиляция.** Вариант OnStatusApplied по SG_Polymorph_BeastShape → BOOST с Passives → OnCombatStarted с проверкой группы и носителя → _3 прошёл. **Проверить.** Сравните выдачу до формы, при входе и из носителя в новом бою. Отдельно проверяйте восстановление, расход, возврат и снятие вещи. Удаление носителя само по себе не снимает ранее выданную ступень. Превращение внутри боя пропустит уже прошедший OnCombatStarted.

## Повторная доставка события

**Игра.** В одной форме пользователь наблюдал все три ступени. В другой второе применение сразу показало третью. Раздельные счётчики позволили продолжить расход после смены формы.

**Компиляция.** Сравните все пути выдачи пассивки, включая автоматическое добавление в PassivesOnEquip и явную выдачу через StatusData.Passives. В проверенном случае один логический проход из первой ступени давал вторую, два последовательных прохода давали третью. Это совместимо с наблюдением. Число фактических вызовов в движке неизвестно.

**Проверить.** Сопоставьте идентификатор применения, источник, SpellId и хронологию наложения и снятия статусов. Разделите условия переходов так, чтобы повторная доставка того же события сохраняла достигнутую ступень. Проверьте исходную кнопку после смены формы и при повторной выдаче, снятие предмета и границу следующего хода.
