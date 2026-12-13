# Шаблон упаковки самостоятельного Lua-мода BG3SE

**Проверено в игре 13 декабря 2026.** Порядок модов сохранился у серверного диагностического мода 1.2.0 и у расширения 1.0.1 с клиентским и серверным загрузчиками на официальном BG3SE v33. Предыдущие ревизии вызывали сброс. Изменения вносились вместе, поэтому конкретное поле, вызвавшее сброс, не установлено. Этот шаблон воспроизводит проверенную комбинацию для Lua Add-on. Он не задаёт требований ко всем типам PAK.

## Структура

Упаковывайте содержимое каталога package. Внутри архива первым каталогом будет Mods. Выберите собственные имя каталога, уникальный ModTable и новый UUID. При обновлении сохраняйте их и повышайте версию в обоих местах. Для серверного мода достаточно BootstrapServer.lua. В двухконтекстном моде добавьте BootstrapClient.lua. В каждом загрузчике можно вывести свою метку через print. Файл modsettings.lsx принадлежит профилю пользователя.

```text
package/
  Mods/ExampleRuntime/
    meta.lsx
    ScriptExtender/
      Config.json
      Lua/
        BootstrapServer.lua
        BootstrapClient.lua
```

**Config.json** для целевого BG3SE v33. Версию указывают по реально используемому API. BG3SE устанавливается отдельно.

```json
{"RequiredVersion":33,"ModTable":"ExampleRuntime","FeatureFlags":["Lua"]}
```

**meta.lsx** в UTF-8. Замените демонстрационный UUID своим. Число 36028797018963968 соответствует 1.0.0.0. Поля Version64 в ModuleInfo и PublishVersion должны совпадать. В этом шаблоне TargetModes и ModuleInfo расположены на одном уровне.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<save>
  <version major="4" minor="0" revision="9" build="328"/>
  <region id="Config">
    <node id="root">
      <children>
        <node id="Dependencies"/>
        <node id="ModuleInfo">
          <attribute id="Author" type="LSWString" value="Example Runtime"/>
          <attribute id="CharacterCreationLevelName" type="FixedString" value=""/>
          <attribute id="Description" type="LSWString" value="Small Lua add-on"/>
          <attribute id="Folder" type="LSWString" value="ExampleRuntime"/>
          <attribute id="GMTemplate" type="FixedString" value=""/>
          <attribute id="LobbyLevelName" type="FixedString" value=""/>
          <attribute id="MD5" type="LSString" value=""/>
          <attribute id="MainMenuBackgroundVideo" type="FixedString" value=""/>
          <attribute id="MenuLevelName" type="FixedString" value=""/>
          <attribute id="Name" type="LSWString" value="Example Runtime"/>
          <attribute id="NumPlayers" type="uint8" value="4"/>
          <attribute id="PhotoBooth" type="FixedString" value=""/>
          <attribute id="StartupLevelName" type="FixedString" value=""/>
          <attribute id="Tags" type="LSWString" value=""/>
          <attribute id="Type" type="FixedString" value="Add-on"/>
          <attribute id="UUID" type="FixedString" value="bf7ec5ef-ee29-4ad1-896d-ec3385a356fb"/>
          <attribute id="Version64" type="int64" value="36028797018963968"/>
          <children>
            <node id="PublishVersion">
              <attribute id="Version64" type="int64" value="36028797018963968"/>
            </node>
            <node id="Scripts"/>
          </children>
        </node>
        <node id="TargetModes">
          <children>
            <node id="Target">
              <attribute id="Object" type="FixedString" value="Story"/>
            </node>
          </children>
        </node>
      </children>
    </node>
  </region>
</save>
```

## Воспроизводимая сборка

Используйте .NET 8 SDK и [Norbyte LSLib 1.20.4](https://github.com/Norbyte/lslib/releases/tag/v1.20.4). SHA-256 проверенного архива ExportTool — `5e02368fb8acafda9b45acba37a3f3bf507fc3d65a083a159abbeab06337190e`. SHA-256 LSLib.dll — `5dfe246b93cbc95531e011dbf18478c665a9de4f922f8b4a2b73da5a865c76d0`.

В отдельный каталог сборки скопируйте DLL из Packed/Tools, включая зависимости. Сохраните там следующие два файла. Исходное дерево package и результаты сборки держите за пределами друг друга.

**Pack.csproj**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup><TargetFramework>net8.0</TargetFramework><OutputType>Exe</OutputType></PropertyGroup>
  <ItemGroup><Reference Include="LSLib"><HintPath>LSLib.dll</HintPath></Reference></ItemGroup>
</Project>
```

**Program.cs**. Порядок по глубине и имени ставит метаданные перед Config и скриптами. Параметры записи явные. Код предполагает шаблон из 17 атрибутов и непустые файлы Lua.

```csharp
using LSLib.LS;
using LSLib.LS.Enums;
using System.IO;
using System.Linq;
using System;
var build=new PackageBuildData {
    Version=PackageVersion.V18, Hash=false, Compression=CompressionMethod.LZ4,
    CompressionLevel=LSCompressionLevel.Default, Priority=0, Flags=0
};
var names=Directory.GetFiles(args[0],"*",SearchOption.AllDirectories)
    .Select(file=>Path.GetRelativePath(args[0],file).Replace((char)92,'/'))
    .OrderBy(path=>path.Count(c=>c=='/')).ThenBy(path=>path,StringComparer.Ordinal);
foreach(var name in names)
    build.Files.Add(PackageBuildInputFile.CreateFromFilesystem(Path.Combine(args[0],name),name));
using(var w=PackageWriterFactory.Create(build,args[1])) w.Write();
new Packager().UncompressPackage(args[1],args[2]);
using var pkg=new PackageReader().Read(args[1]);
if (pkg.Files.Count!=build.Files.Count || pkg.Files.Any(f=>(byte)f.Flags!=0x22))
    throw new InvalidDataException("Unexpected entry count or compression");
var metaFile=Directory.GetFiles(args[2],"meta.lsx",SearchOption.AllDirectories).Single();
using var stream=File.OpenRead(metaFile);
var root=new LSXReader(stream).Read().Regions["Config"];
var info=root.Children["ModuleInfo"].Single();
if (!root.Children.ContainsKey("TargetModes") || !info.Children.ContainsKey("Scripts") ||
    !info.Children.ContainsKey("PublishVersion") || info.Attributes.Count!=17)
    throw new InvalidDataException("Unexpected LSX schema");
Console.WriteLine("PASS LSLib LSXReader ModuleInfo, PublishVersion, Scripts, TargetModes and LZ4 0x22");
```

Запустите из каталога сборки с тремя путями. Используйте новый пустой каталог распаковки и отдельный выходной файл.

```text
dotnet run -- "../package" "../ExampleRuntime.pak" "../unpacked"
```

## Приёмка

1. Сверьте входные и извлечённые файлы побайтово, повторите сборку и сравните SHA-256. Проверьте пути, регистр, LSXReader, JSON, загрузчики, UUID и идентичность двух версий в LSX.
2. В LSPK v18 проверьте одну часть, flags=0, priority=0 и нулевые байты заголовка с 22 по 37 включительно. Пустой атрибут MD5 в LSX проверяется отдельно. Hash=false отключает расчёт заголовочного хеша. Флаг каждой сжатой записи равен 0x22, LZ4 Default. Проверяйте `(смещение − 40) mod 64 = 0` для начала файлов и каталога. Заполнитель 0xAD. За выравнивание отвечает [PackageWriter](https://github.com/Norbyte/lslib/blob/v1.20.4/LSLib/LS/PackageWriter.cs).
3. Оставьте одну копию PAK с данным UUID в тестовом профиле. Сохраните прежний порядок. Активируйте мод и экспортируйте порядок, запустите до меню и сравните активные UUID и их последовательность после повторного чтения. Загрузите тестовое сохранение и проверьте свежие метки каждого ожидаемого контекста. Успешность игровой механики оцените отдельно.
4. При повторном сбросе сохраните modsettings.lsx до и после, версию игры, версию расширителя и доступные журналы. Само сообщение менеджера не указывает точную причину. Возможность распаковки файла не гарантирует запуск игры.
