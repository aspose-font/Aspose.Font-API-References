---
title: "Класс TtfCMapTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfCMapTable. Представляет таблицу cmap файла шрифта TTF"
type: docs
weight: 1040
url: /ru/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Представляет таблицу "cmap" файла шрифта TTF.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Получает тег таблицы. |

## Методы

| Имя | Описание |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Ищет и возвращает Unicode CMap. Если существует CMap ucs-4 — возвращает её первой; иначе — возвращает любой найденный Unicode CMap. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Возвращает все подтаблицы из таблицы CMap. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Возвращает подтаблицы CMap для planformId и platformSpecificId. |

## Другие члены

| Имя | Описание |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Предоставляет краткую информацию о подптаблице CMap. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


