# Повторный выбор и геометрия Zone

## Снаряды

**BG3.** У [Eldritch Blast](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L6860) и [Scorching Ray](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L13440) количество выборов задаёт AmountOfTargets, по одному снаряду на выбор, с Attack(AttackType.RangedSpellAttack). [Magic Missile](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt#L11723) допускает несколько попаданий по одной цели без независимых бросков атаки. Рассматривайте отдельно число выборов, верхний предел, число снарядов на выбор, проверку ранее выбранных сущностей и место вычисления SpellRoll. Проверяйте итоговые флаги после using, включая IgnorePreviouslyPickedEntities.

**Игра.** В испытанном варианте ModifyNumberOfTargets(Override,2,false) с ModifyMaximumTargets(Override,2) позволил выбрать двух разных противников, повторный выбор одного не прошёл. Это наблюдение относится ко всей конфигурации. Гарантии для другого типа модификации нет.

**Проверить.** [Twinned](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Passive.txt#L1174) и [Split Enchantment](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/SharedDev/Data/Passive.txt#L1550) используют false. [Добавочный снаряд Magic Missile](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Gustav/Data/Passive.txt#L482) использует true. [Справочник](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/bg3-schema/stats/reference/functors-boosts.md#modifynumberoftargets) связывает bool с разными целями. [Описание структуры](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/Components/Spell.h#L18-L29) не раскрывает этот параметр. Поменяйте только bool и проверьте A, A+A, A+B, отмену, смерть первой цели, независимые d20 и расход ресурса. Отдельно считайте OnCast и события урона. Возможный контроль при неудаче — локальный Projectile с явным AmountOfTargets, ProjectileCount 1 и исходным броском.

## Угол и дальность

**ParaTool.** В [Modifiers](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Resources/Schema/Modifiers.txt#L261-L369) Angle и Range имеют тип ConstantInt. [ExtraData](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Artifacts/ArtifactCompiler.cs#L724-L725) сохраняет дробную строку при экспорте. Это не подтверждает дробную геометрию клиента. В просмотренных ванильных Stats явных дробных примеров этих полей не обнаружено.

Для геометрического сектора отношение площадей равно (α₂/α₁) × (r₂/r₁)². Если заданы множитель площади K и относительный множитель угла A, то r₂ = r₁√(K/A). При приоритете дальности выберите ближайший допустимый радиус и пересчитайте угол по фактическому радиусу. Сопоставьте соседние целые углы по отклонению от требуемой площади. Укажите фактическое изменение и округление.

**Проверить.** Сравнить предпросмотр и попадания вдоль оси, за границей дальности и по обе стороны половинного угла. Контролировать уклон, размеры моделей и препятствия. Сверить все выдаваемые SpellId, повторные применения и уровни после наследования.

## Приёмка от 13 декабря 2026 года

**Игра.** Пользователь подтвердил корректную работу обеих итоговых версий, включая конфигурацию с true и целочисленную геометрию. Для сходного исходного режима это положительный практический ориентир. Общая приёмка не даёт отдельных трассировок бросков или замеров геометрии и не доказывает универсальное значение bool во всех режимах модификации.
