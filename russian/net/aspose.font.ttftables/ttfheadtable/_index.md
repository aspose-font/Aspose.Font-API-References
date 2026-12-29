---
title: "Класс TtfHeadTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfHeadTable. Представляет таблицу head файла шрифта TTF"
type: docs
weight: 1130
url: /ru/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

Представляет таблицу "head" файла шрифта TTF.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | Получает uint32 checkSumAdjustment. Для вычисления: установить его в 0, вычислить контрольную сумму для таблицы 'head' и поместить её в каталог таблиц, просуммировать весь шрифт как uint32, затем сохранить B1B0AFBA - сумма. Контрольная сумма для таблицы 'head' не будет ошибочной. Это нормально. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Получает longDateTime созданную международную дату. |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | Получает uint16 flags. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | Получает int16 fontDirectionHint. 0 Смешанные направленные глифы; 1 Только сильно слева направо глифы; 2 Как 1, но также содержит нейтральные; -1 Только сильно справа налево глифы; -2 Как -1, но также содержит нейтральные. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Получает fixed fontRevision, установленный производителем шрифта. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | Получает int16 glyphDataFormat 0 для текущего формата. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | Получает int16 indexToLocFormat 0 для коротких смещений, 1 для длинных. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | Получает uint16 lowestRecPPEM — минимальный читаемый размер в пикселях. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | Получает uint16 macStyle. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | Получает uint32 magicNumber, установленный в 0x5F0F3CF5. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Получает longDateTime изменённую международную дату. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | Получает uint16 unitsPerEm в диапазоне от 64 до 16384. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Фиксированная версия 0x00010000 если (версия 1.0). |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Получает FWord xMax для всех ограничительных рамок глифов. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Получает FWord xMin для всех ограничительных рамок глифов. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Получает FWord yMax для всех ограничительных рамок глифов. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Получает FWord yMin для всех ограничительных рамок глифов. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Получает тег таблицы. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


