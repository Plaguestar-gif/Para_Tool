# Как написать расширение для одного VFX в BG3SE v33

**RESEARCH CLOSED — Experimental reference implementation for spell-specific VFX extensions.**

PTRE 1.0.7 — экспериментальная реализация. Начните с одной версии заклинания, одного эффекта и одной операции. Фрагменты ниже показывают места интеграции в Lua. Они не являются готовым модом. Публичному читателю достаточно этой страницы и связанных открытых справочников. Внутренние имена функций PTRE указаны для сопоставления с кодом, они не входят в API BG3SE.

## 1. Сначала выберите эксперимент

| Цель | Первая проба | Основание |
|---|---|---|
| Длительный эффект | Сравнить внешний вектор и скаляр одной группы компонентов, затем объединять | [A и B · результаты](runtime-extension.md#ptre-107), [сравнение коррекций](bg3se-client-vfx.md) |
| Дополнительный визуал | Создать приватную композицию на известной позиции и удалить по возвращённому ключу | [Spawn · два контрольных повтора](bg3se-client-vfx.md) |
| Граница поля | Выбрать подходящий по форме донор, измерить номинал, менять масштаб его живой декали | [C и D · проекция](bg3se-projection.md) |
| Мобильная аура или короткая вспышка | Развести SELF и BURST, определить центральный слой отдельно от эффектов попадания | [E · границы переноса](runtime-extension.md#ptre-107) |

**Переиспользовать** можно парсер ограниченных деклараций, разделение клиент/сервер, ключ применения, безопасное чтение, проверку владения, учёт изменений и очистку. **Подбирать заново** нужно SpellId каждого уровня и перемещения, статус и траекторию, GUID композиции и слоёв, ожидаемые типы компонентов, точку привязки, допуски, единицы, материал и срок действия. Подбор по одному названию или порядковому номеру слота ненадёжен.

## 2. Опишите действие данными

В ParaTool проверьте итоговые Stats после наследования. Идите от UnlockSpell к SpellData, SpellProperties, создаваемому объекту и реальному статусу поля. У владельца может быть отдельный управляющий статус. Проверьте StatusEffect целевого статуса. Для снаряда сопоставьте Trajectories, HitEffect и новый Effect у центра взрыва. Не считайте каждый HitEffect центральным слоем.

Пример синтетического имени скрытой PassiveData V2 в PassivesOnEquip — `AMP_Demo_Passive_PTRE_V2_FIELD_1500_Target_Demo_Field__DEMO_AURA`, Properties=IsHidden. Требуются собственные существующие записи предмета, заклинания и статуса. 1500 означает ×1,5. FIELD, SHIFT, SELF получают статус, BURST — 32 шестнадцатеричные цифры GUID траектории. Для каждого SpellId нужна своя декларация. Пассивка передаёт данные, Lua устанавливается в моде отдельно.

`Lab.lua: parse, scan`. В обоих загрузчиках при Ext.Events.SessionLoaded:Subscribe перебрать Ext.Stats.GetStats("PassiveData"). V2 ограничивает длины имени/кода/заклинания/связи до 220/42/84/84, множитель 250–6000 тысячных. Проверяйте префикс, список допустимых видов, отсутствие дубликатов SpellId и точное членство в списке пассивок. Не выполняйте строки из Stats. Для одного заранее известного правила достаточно следующего фрагмента.

```lua
local marker = "AMP_Demo_Passive_PTRE_V2_FIELD_1500_Target_Demo_Field__DEMO_AURA"
local spell, status = "Target_Demo_Field", "DEMO_AURA"
local function resolve()
    local item, sp = Ext.Stats.Get("AMP_Demo"), Ext.Stats.Get(spell)
    local st = Ext.Stats.Get(status)
    if not item or not sp or not st or not Ext.Stats.Get(marker) then return end
    local names = ";" .. (item.PassivesOnEquip or ""):gsub("%s","") .. ";"
    if not names:find(";" .. marker .. ";", 1, true) then return end
    if sp.ModifierList ~= "SpellData" or st.ModifierList ~= "StatusData" then return end
    return st.StatusEffect
end
```

## 3. Свяжите серверные события с клиентом

`Lab.lua: cast, bind, verify, stop`. В BootstrapServer.lua и BootstrapClient.lua создайте канал под своим UUID и одним именем. Один клиент не передаёт другому свои ECS-дескрипторы. Сервер хранит pending и live по владельцу, увеличивает serial, объединяет повторные события одного action. Нормализуйте GUID из Osiris до UUID без префикса. Сохраните точку из UsingSpellAtPosition. Пример интерфейса для ваших функций cast, canonical, bindStatus и stopStatus.

```lua
local net = Ext.Net.CreateChannel(ModuleUUID, "demo_vfx")
-- Сервер
local function onCast(w, s, action, p)
    if s == spell and Osi.HasPassive(w, marker) == 1 then
        cast(canonical(w), s, action, p)
    end
end
local listen = Ext.Osiris.RegisterListener
listen("UsingSpell", 5, "after", function(w,s,_,_,a) onCast(w,s,a) end)
listen("UsingSpellAtPosition", 8, "after", function(w,x,y,z,s,_,_,a)
    onCast(w,s,a,{x,y,z})
end)
listen("StatusApplied", 4, "after", bindStatus)
listen("StatusRemoved", 4, "after", stopStatus)
-- Вызывать после проверки соответствующего события
local function send(q, op)
    net:Broadcast({op=op, owner=q.owner, serial=q.serial, key=marker,
                   id=q.id, point=q.point})
end
```

В bindStatus(who, statusId, cause, action) сравнить статус, action при двух ненулевых значениях и владельца. У `Ext.Entity.Get(id)` проверить `IsSummon.Summoner` либо `IsSummon.Owner` через `Ext.Entity.HandleToUuid`. Для SELF требовать id == owner. При недоказанной связи пропустить изменение. Повторно проверять Osi.HasPassive и Osi.HasActiveStatus(id,status) до stop. При снятии завершать только совпадающую пару id и status.

```lua
-- Клиент, тот же канал
local net = Ext.Net.CreateChannel(ModuleUUID, "demo_vfx")
net:SetHandler(function(m)
    if type(m) ~= "table" or m.key ~= marker or type(m.serial) ~= "number" then return end
    -- dispatch реализует переходы ниже и валидирует UUID и координаты
    dispatch(m)
end)
```

cast открывает новую запись по owner + serial. point уточняет координаты. bind подтверждает объект, stop закрывает запись. Для трёх последних событий требуйте текущий serial и владельца. Поздние события от старого действия отбрасывайте. SHIFT закрывает прежний захват и требует повторной проверки. Для BURST постоянного bind может не быть.

## 4. Найдите один живой слой

`Lab.lua: definitions, snapshot, tryLayer, sample` и `Live.lua: valid, M.select`. Сначала включите только чтение. MultiEffectInfo описывает композицию, EffectInfo содержит строки, EffectResourceGuid указывает на ресурс. Живой ECS Effect ссылается на этот ресурс. UUID строки, GUID композиции, GUID ресурса и ключ экземпляра различны.

```lua
local function describe(g)
    local def = Ext.StaticData.Get(g, "MultiEffectInfo")
    if not def then return end
    for _, row in pairs(def.EffectInfo) do
        local id = row.EffectResourceGuid
        local res = Ext.Resource.Get(id, "Effect")
        print(id, res and res.EffectName, row.Flags)
    end
end
local function inspect(e)
    local fx = e.Effect
    if not fx or not fx.Initialized or not fx.EffectResource then return end
    print(Ext.Utils.HandleToInteger(e), fx.EffectResource.Guid)
    if not fx.Timeline then return end
    for _, x in pairs(fx.Timeline.Components) do
        print(Ext.Types.GetObjectType(x), x.ID, x.IsActive)
    end
end
for _, e in pairs(Ext.Entity.GetAllEntitiesWithComponent("Effect")) do
    local ok, err = pcall(inspect, e)
    if not ok then print(err) end
end
```

Снимите список до каста. Через `Ext.Entity.OnCreateDeferred("Effect", fn)` и `OnDestroyDeferred` отслеживайте появление и уход. Сравните новую выборку с базой. Нужны полное чтение идентичности, ожидаемый GUID, время создания, `e.Visual.Visual` типа Effect, координаты `WorldTransform.Translate` и `obj.Transform.Transform.Translate`, проверка Effect.Parent, Visual.Parent и VisualEntity. Исключите корни объекта и персонажа. Близость отсоединённого слоя не гарантирует владельца. При конфликте или неполном обходе не пишите. В PTRE два наблюдения от 90 мс, окно 6,5 с, допуски поля 0,15 м и SELF 0,65 м. Эти числа специфичны для опыта.

`Common.lua: P.access`. В lua-dos проверяйте наличие через `if not proxy`. Сравнение с nil может вызвать нативный __eq. Защитите чтение каждого звена, вызов pairs, шаг итератора, тело и tostring отдельно через pcall. Ошибка необязательного описания не должна прерывать диагностику остальных слотов. Ошибка идентификации должна блокировать запись. Между событиями сохраняйте только скаляры и копии чисел.

## 5. Scale · измените одну группу

`Live.lua: adjust, components, override, M.tick, M.finish`. После отбора заново получите e по полному целочисленному ключу. Для каждого x проверьте уникальность ID и отличие от шаблонов EffectResource.EffectComponents и Constructor.EffectComponents. Если набор шаблонов пуст или сравнение неопределённо, откажитесь. Не редактируйте кривые, ресурсы и общие материалы.

```lua
local function reacquire(k)
    local n = tonumber(k)
    if not n or tostring(n) ~= k then return end
    local e = Ext.Utils.IntegerToHandle(n)
    if e and e:IsAlive() and tostring(Ext.Utils.HandleToInteger(e)) == k then return e end
end
-- Только после повторной проверки ресурса, владельца и цели
local function scalar(x, base, factor, undo)
    local goal = base * factor
    if base <= 0 or goal <= 0 or goal > 64 then return end
    local from, to = base, goal
    if undo then from, to = goal, base end
    if math.abs(x.UniformScale - from) > 0.0002 then return end
    x.UniformScale = to
    return math.abs(x.UniformScale - to) <= 0.0002
end
```

- Для наружной пробы скопировать три числа `v.WorldTransform.Scale` и вызвать `v:SetWorldScale({bx*f,by*f,bz*f})`. Проверить снова через задержку. Для частиц применять scalar к ParticleSystemComponent, для поверхностной группы — к BillboardComponent, ModelComponent и DecalComponent. Отдельный вектор `x.ScaleMultiplier={bx*f,by*f,bz*f}` сбрасывался. EmitPosition относится к положению эмиссии, не является размером частицы. Не изменять общую ParticleScaleProperty.
- Сначала сравнить группы отдельно. full объединяет внешний вектор и оба скалярных прохода. Не обещать линейного соответствия картинки множителю. Хранить базу по ключу, типу, ID и полю. Повторять запись лишь после возврата к базе. В PTRE максимум 8 попыток на поле, 3 для векторного опыта. При дрейфе остановиться. Восстанавливать только своё последнее значение.
- В `Particles.lua: override` у **собственного** обработчика после проверки независимости MultiEffectInfo, массива и строки от StaticData применяется `row.Flags = row.Flags | 0x10` (UseScaleOverride), затем `sys:UpdateMultiEffect(handlerEntity)`. Сверить флаги банка. Для живого оригинала требовать единственный активный ClientEffectHandler с совпадающими InitInfo.SourceEffect.Entity, TargetEffect.Entity, MultiEffectDefinition и ConditionalEffects[1].Effect. Нельзя подставлять встроенный статус вместо ECS-обработчика. На оригинале в этой серии был отказ. Не скрывать оригинал по GUID.

## 6. Spawn и Radius · добавьте собственную проекцию

`Probe.lua: startCopy, monitor, privateStep, endCopy`. Используйте композицию, которая уже показывает нужную форму. Если требуется тонкий край, начните с прозрачной середины. Проверьте зависимости, Pivot, TargetBone и DetachTarget. Нужен известный номинал и позиция. Число в подсказке не управляет ресурсом.

```lua
local sys = Ext.System.ClientEffectHandler
local function create(g, actor, source, target, point, metres)
    local h = sys:InitMultiEffect({
        MultiEffectDefinition=g, Player=actor, FXScale=1, ZoneRange=metres,
        SourceEffect={Entity=actor, Position=source, Flags=3},
        TargetEffect={Entity=target, Position=point, Flags=target and 3 or 2}
    })
    if h then return tostring(Ext.Utils.HandleToInteger(h)) end
end
local function remove(k, g)
    local h = reacquire(k)
    if not h then return end
    local ctrl = h.ClientEffectHandler and h.ClientEffectHandler.Handler
    if ctrl and ctrl.InitInfo.MultiEffectDefinition == g then
        return sys:DestroyMultiEffect(h)
    end
end
```

До создания установить конечный срок и обработчики отмены. Передать в target персонажа для owner, объект для object, nil для point. `Ext.Level.GetHeightsAt(x,z)` помогает выбрать ближайшую подходящую высоту центра. Проекцию на рельеф задаёт ресурс. Следить за IsActive и каждым ConditionalEffects[i].Effect. Сопоставить ожидаемые GUID, разные ключи и позицию. Для нескольких слоёв начать с наблюдения всей известной группы. При SHIFT удалять старую собственную композицию до следующего создания. Не вызывать DestroyMultiEffect на чужом экземпляре.

`Radius.lua: R.resolve, R.anchor, R.adjust, R.layers` и `Projection.lua: describe, M.step, materialTest`. После проверки ровно одной активной частной декали и отсутствия общего шаблона выполнить одну пробу.

```lua
local function fit(x, statusId, nominal)
    local st = Ext.Stats.Get(statusId)
    local r = st and tonumber(st.AuraRadius)
    if not r or not (r >= 0.5 and r <= 25) or nominal <= 0 then return end
    return scalar(x, x.UniformScale, r / nominal, false) -- однократно
end
```

Если AuraRadius отсутствует, остановить auto. Не подменять его дальностью каста. Для дробного результата измерить край в игре. Стартовая задержка изменения может показать исходный размер. Отдельные варианты для разных кастов, где x — проверенный компонент, d — его DecalEntity.Decal.Decal.

```lua
x.Brightness = 2
-- отдельный тест оттенка
x.Color = {0, 1, 1, x.Color[4]}
-- отдельный тест всей проекции
d.Opacity = 0.3
-- отдельный тест геометрии, включая глубину
local v = d.Dimensions
d.Dimensions = {v[1]*ratio, v[2]*ratio, v[3]*ratio}
```

Не применять все строки сразу. Для уникального именованного активного параметра сначала проверить `d.ActiveMaterial`, Initialized, отсутствие Flags.Queued и обратную ссылку RenderableObject. Варианты `ap:GetScalar(name)`, `ap:SetScalar(name,value)`, `ap:GetVector4(name)` и `ap:SetVector4(name,rgba)` относятся к AppliedMaterial. Сверять ParameterName, Enabled и тип в Material.Parameters.ScalarParameters или VectorParameters. При нуле или нескольких кандидатах остановиться. Не менять Material. [Критерии и отрицательные результаты](bg3se-projection.md).

## 7. Ограничьте стоимость и завершайте каждую привязку

Время измерять `Ext.Timer.MonotonicTime()`. Через `Ext.Timer.WaitFor(1000, fn)` планировать один следующий вызов с проверкой поколения записи. В начале допустим короткий частый контроль. После выбора переходить к одному ключу, не сканировать мир каждый кадр. У PTRE интервалы сопровождения 100, 500, затем 1000 мс. Для приватной проекции 250 мс. Это настройки стенда и прототипа, не гарантированные оптимумы.

При stop, потере статуса или пассивки, ручном отключении, новом cast, тайм-ауте и Ext.Events.GameStateChanged завершить владение. Остановить таймеры логически через смену поколения. Попытаться вернуть поля только на подтверждённом оригинале и удалить только созданные экземпляры. При неудаче очистки блокировать повторный запуск. На SessionLoaded отбросить старые ключи. Не предполагать, что загрузка сохранения автоматически восстановит состояние.

## 8. Упакуйте и проверьте

Возьмите [полный шаблон структуры, метаданных и сборки](bg3se-packaging.md). Собственный UUID, ModTable и канал. Два Bootstrap-файла, один общий модуль через Ext.Require. LSLib 1.20.4, LSPK v18, Hash=false, нулевой MD5 заголовка, LZ4 Default 0x22, выравнивание от конца 40-байтового заголовка по 64 байта. Сверить обе Version64, распакованные байты, загрузку двух контекстов и порядок модов.

Минимальный протокол приёмки для нового эффекта:

1. Контроль без записей, фиксированная камера и одинаковая фаза. Сохранить owner, spell, serial, status, object, координаты, GUID и число кандидатов.
2. Один метод за каст. Раздельно записать вызов, немедленное чтение, позднее чтение и видимый результат. Сравнить игровую область и расход ресурсов с контролем.
3. Проверить перенос, повторный каст, полный срок, снятие концентрации, отключение и загрузку. Сравнить списки созданных и удалённых ключей.
4. Два владельца с одинаковым ресурсом, в том числе обычное заклинание. При неоднозначности безопасным результатом считается пропуск. Для границы дополнительно измерить расстояния на ровной земле и склоне.

Статусы доказательств и пределы переноса собраны в [итоговой матрице](runtime-extension.md#ptre-107).
