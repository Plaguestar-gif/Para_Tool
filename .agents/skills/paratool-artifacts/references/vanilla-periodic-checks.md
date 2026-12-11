# Ванильные периодические испытания

При проверке ванильной записи начните с `Vanilla_Spells.txt` для исходного заклинания и `Vanilla_Statuses.txt` для оставленного им состояния.

- `Target_HoldPerson` задаёт первоначальный бросок в `SpellRoll`. У `HOLD_PERSON` повторная проверка указана в `RemoveConditions` и привязана к `RemoveEvents "OnTurn"`.
- `Projectile_ArrowOfFire` проверяет Ловкость для дополнительного огненного урона в `SpellProperties`. Создание поверхности и вызов отдельного снаряда записаны другими функторами. У базового `BURNING` собственного вызова `SavingThrow` нет.

Сверяйте точный ID и версию записи. [Ванильные заклинания](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Spells.txt) · [Ванильные состояния](../../../../ParaTool.Core/Resources/Vanilla/Vanilla_Statuses.txt)

Для испытания в StartTurn сначала проверьте реальные роли контекста и выбранную КС. Поведение разового именованного посредника из OnApplyFunctors не переносится автоматически на TickFunctors. Сценарии с дальностью, удалением ауры и участием в бою описаны в [справочнике по боевым аурам](combat-auras.md).
