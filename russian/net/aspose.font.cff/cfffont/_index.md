---
title: "Класс CffFont"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Cff.CffFont. Представляет Compact Font Format CFF"
type: docs
weight: 30
url: /ru/net/aspose.font.cff/cfffont/
---
## CffFont class

Представляет компактный формат шрифта (CFF).

```csharp
public class CffFont : Font
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Получает/устанавливает общие настройки для шрифтов CFF. Эти настройки используются в разных сценариях и могут быть изменены для каждого отдельного шрифта. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Получает кодировку шрифта. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Получает определение шрифта. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Получает семейство шрифта. Установщик семейства шрифта пока не реализован. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Получает или устанавливает имя гарнитуры шрифта. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Получить имена шрифтов. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Получает функциональность сохранения шрифта. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Получает стиль шрифта. Это значение вычисляется и представляется в обобщённом типе. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Получает тип шрифта. Возвращает значение FontType.CFF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Доступ к глифам шрифта. Получает глифы и их идентификаторы. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Получает спецификацию типа идентификатора глифа. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Получает значение, указывающее, что шрифт является cid-keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Получает метрики шрифта. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Получает количество глифов в шрифте. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Получает имена postscript шрифта. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Получает или устанавливает стиль шрифта. Это необработанное строковое значение, предоставляемое файлом шрифта. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Получает аксессор для первого DICT верхнего уровня в структуре Top DICT INDEX. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Преобразует Font в другой формат. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Преобразует font в другой формат, используя указанные параметры конвертации. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Возвращает массив всех идентификаторов глифов, доступных в шрифте. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа CFF Font может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа CFF Font может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Возвращает глиф по имени глифа. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Возвращает глиф по идентификатору глифа. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Получает представление глифов для текста. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Получает поставщика для указанного типа структуры CFF INDEX. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Сохраняет Font в оригинальном формате. |
| virtual [Save](../../aspose.font/font/save/)(string) | Сохраняет Font в оригинальном формате. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Сохраняет Font в указанный формат. |

### См. также

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


