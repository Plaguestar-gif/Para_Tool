# Объект, свет и постоянные эффекты

**BG3.** Разделяйте дальность до центра, предпросмотр, радиус отбора ауры, фильтр получателей, GameplayLight и отрисовку. У [Cloud of Daggers](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Spell_Target.txt#L7197) и [Silence](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Spell_Target.txt#L7897) заклинание создаёт объект со статусом. [Darkness](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Spell_Target.txt#L7322) создаёт поверхность. Копирование поверхности ради рисунка меняет игровой мир.

* [ScaleMultiplier](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/Components/Boosts.h#L360) хранит float. У [Enlarge](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Status_BOOST.txt#L2593) есть также ObjectSize и игровые бонусы. [Входное условие](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Spell_Target.txt#L4578) ограничено персонажами. Отдельно проверяйте применимость Boost к item, влияние на Bounds и физику, наследование масштаба прикреплёнными частицами.
* [VisualTemplate и PhysicsTemplate](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/RootTemplates.h#L88-L89) независимы в данных. [VFXScale](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/RootTemplates.h#L409-L435) описан у CharacterTemplate. Доступность у ItemTemplate не подтверждена. [FXScale в SpellData](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Resources/Schema/Modifiers.txt#L309) имеет тип ConstantInt. В [обработчике клиента](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/Effect.h#L21-L37) FXScale и ZoneRange раздельны. Поле заклинания может относиться только к фазе применения.
* [MultiEffectInfo](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/GuidResources.h#L1283-L1319) объединяет несколько дорожек. Проверяйте привязку к источнику, цели, кости, тегам, ключам анимации и [флагам](https://github.com/Norbyte/bg3se/blob/2aee1edcb5741b63b948a39f5f14e3f64d07b084/BG3Extender/GameDefinitions/Enumerations/Engine.inl#L788-L799). Несколько GUID в строке StatusEffect не подтверждены. [Ванильный Summon](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/SharedDev/Data/Spell_Target.txt#L11513) допускает несколько состояний одного объекта. Дополнительный скрытый BOOST без механики получателей может вызвать событие наложения. При строгом запрете дополнительных событий предпочтителен единый ресурс на имеющемся статусе.
* [Семейство AI_HELPER_AVOIDAREA](https://github.com/PixelMonster717/BG3ModMaker-data/blob/f2a24c3b89b2286e35a4fec9de204bc0af319fd8/reference/stats-vanilla/Shared/Data/Status_BOOST.txt#L8164-L8190) меняет и радиус, и GUID. Разные ресурсы на каждую геометрию возможны. Видимость конкретных дорожек и автоматическая подстройка одного ресурса отсюда не следуют.

**ParaTool.** [EffectLibrary](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Effects/EffectLibrary.cs#L8-L98) читает установленные ресурсы и имена .lsfx. [StatusDefinition](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Artifacts/ArtifactDefinition.cs#L397-L445) имеет именованные поля эффектов. ExtraData экспортирует пары ключ/значение SpellData и не создаёт ресурсы. [Генератор шаблонов](https://github.com/Plaguestar-gif/Para_Tool/blob/c40dd7b51860d570f9abbccc47f0e1d31f8904c2/ParaTool.Core/Patching/AmpPatcher.cs#L1189-L1368) различает item артефакта и character призыва. Коллекции отдельных вспомогательных item и авторинга MultiEffect в модели 0.7.13 нет. Для статических собственных ресурсов возможен дополнительный пакет без обязательного BG3SE.

**Проверить.** Менять одну переменную за опыт. Снимать подготовку, применение, устойчивое состояние, перемещение, очистку и загрузку. Отдельно проверять кромку, попадания, звуки, путь, освещение, выбор цели и число событий. Сначала проверить, виден ли исходный донор на выбранном типе носителя.

## Отрицательные результаты проверки масштаба · 13 декабря 2026

**Игра · PAUSED.** Пользователь проверил пять конфигураций. Ни одна не дала требуемого устойчивого соответствия видимой границы игровой области. Сохранены пять отдельных отрицательных результатов.

| Опыт | Проверявшееся изменение | Результат |
|---|---|---|
| A | ScaleMultiplier у статуса ауры | Цель не достигнута |
| B | Дополнительный StatusEffect существующей ауры | Цель не достигнута |
| C | Дополнительный StatusEffect с масштабом носителя | Цель не достигнута |
| D | FXScale в SpellData создания и перемещения | Цель не достигнута |
| E | Отдельный масштабный BOOST носителя до ауры | Цель не достигнута |

Сведения не позволяют определить, какие дорожки реагировали. Эти испытания не устанавливают общего запрета движка на масштабирование. Исследование приостановлено.

## Клиентская проверка · 13 декабря 2026

[Разрешение экземпляра и ограничения BG3SE](runtime-extension.md) вынесены отдельно. Учитывайте разницу между ссылкой на общий ресурс, вложенным обработчиком состояния и самостоятельной сущностью ClientEffectHandler. Для изолированной пробы нужно подтвердить соответствие конкретному объекту. Результаты прежних опытов с шаблонами не определяют исход клиентской проверки.

**Игра, 13 декабря 2026.** В трёх проверках отдельные ClientEffectHandler отсутствовали в выборке, при этом объект имел Visual. [Результаты и ограничения вывода](runtime-extension.md). Проверяйте отдельно определение MultiEffect, его слой и фактическую привязку дочернего визуала.
