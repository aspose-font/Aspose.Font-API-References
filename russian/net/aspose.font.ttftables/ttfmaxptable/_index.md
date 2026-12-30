---
title: "Класс TtfMaxpTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfMaxpTable. Представляет таблицу maxp файла шрифта TTF."
type: docs
weight: 1210
url: /ru/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

Представляет таблицу "maxp" файла шрифта TTF.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | Получает uint16 maxComponentContours контуров в составном глифе. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | Получает uint16 maxComponentDepth уровней рекурсии, устанавливается в 0, если шрифт содержит только простые глифы. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | Получает uint16 maxComponentElements количество глифов, ссылок на верхнем уровне. |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | Получает uint16 maxComponentPoints точек в составном глифе. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | Получает uint16 maxContours контуров в несоставном глифе. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | Получает uint16 maxFunctionDefs количество FDEF. |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | Получает uint16 maxInstructionDefs количество IDEF. |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | Получает uint16 maxPoints точек в несоставном глифе. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | Получает uint16 maxSizeOfInstructions количество байтов для инструкций глифа. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | Получает uint16 maxStackElements максимальную глубину стека. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | Получает uint16 maxStorage количество ячеек области хранения. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | Получает uint16 maxTwilightPoints точек, используемых в зоне Twilight (Z0). |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | Получает uint16 maxZones, установленное в 2. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | Получает uint16 numGlyphs количество глифов в шрифте. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | Получает версию формата. Используйте свойства MajorNumber и MinorNUmber объекта [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) в шестнадцатеричной нотации для определения используемой версии. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | Получает фиксированную версию 0x00010000, если (версия 1.0). Устарело, используйте свойство [`TableVersion`](./tableversion/) вместо этого. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | Получает тег таблицы. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


