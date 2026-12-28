---
title: "Класс TtfPostTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfPostTable. Представляет таблицу post файла шрифта TTF"
type: docs
weight: 1320
url: /ru/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Представляет таблицу "post" файла шрифта TTF.

```csharp
public class TtfPostTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Получает фиксированный формат (версию) этой таблицы. Устарело, используйте свойство [`TableFormat`](./tableformat/) |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Указывает, что информация о PostScript‑именах глифов в этом файле шрифта не предоставлена. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Получает uint32 isFixedPitch. 0, если шрифт пропорционально интервалирован, ненулевое значение, если шрифт не пропорционально интервалирован (т.е. моноширинный). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Получает фиксированный italicAngle. Наклон курсивом в градусах. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Получает uint32 maxMemType1 Максимальное использование памяти, когда шрифт TrueType загружается как шрифт Type 1. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Получает uint32 maxMemType42 Максимальное использование памяти, когда шрифт TrueType загружается как шрифт Type 42. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Получает uint32 minMemType1 Минимальное использование памяти, когда шрифт TrueType загружается как шрифт Type 1. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Получает uint32 minMemType42 Минимальное использование памяти, когда шрифт TrueType загружается как шрифт Type 42. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Получает фиксированный формат (версию) этой таблицы. Используйте свойства MajorNumber и MinorNUmber объекта [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) в шестнадцатеричной нотации для определения используемой версии. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Получает значение underlinePosition типа FWord. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Получает значение underlineThickness типа FWord. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Получает тег таблицы. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Получает массив индексов глифов по имени глифа |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Получает индекс глифа по имени глифа. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Получает имя глифа по индексу глифа. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


