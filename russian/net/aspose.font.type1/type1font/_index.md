---
title: "Класс Type1Font"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Type1.Type1Font. Представляет шрифт Type1."
type: docs
weight: 1500
url: /ru/net/aspose.font.type1/type1font/
---
## Type1Font class

Представляет шрифт Type1.

```csharp
public class Type1Font : Font
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Получает кодировку шрифта. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Получает определение шрифта. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Получает семейство шрифта. Установщик семейства шрифта пока не реализован. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Получает имя гарнитуры шрифта. Сеттер имени гарнитуры шрифта ещё не реализован. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Получает имена шрифта. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Получает функциональность сохранения шрифта. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Получает стиль шрифта. Это значение вычисляется и представляется в обобщённом типе. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Получает тип шрифта. Возвращает значение FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Доступ к глифам шрифта. Получает глифы и их идентификаторы. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Спецификация типа идентификатора глифа. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Получает метрики шрифта. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Получает количество глифов в шрифте. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Получает имена postscript шрифта. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Получает стиль шрифта. Это необработанная строка, предоставленная файлом шрифта. Сеттер стиля ещё не реализован. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Преобразует Font в другой формат. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Преобразует font в другой формат, используя указанные параметры конвертации. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Возвращает массив всех идентификаторов глифов, доступных в шрифте. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа шрифта Type1 может быть экземпляром класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа шрифта Type1 может быть экземпляром класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Возвращает глиф по идентификатору глифа. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Возвращает глиф по идентификатору глифа. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Получает представление глифов для текста. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Сохраняет Font в оригинальном формате. |
| virtual [Save](../../aspose.font/font/save/)(string) | Сохраняет Font в оригинальном формате. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Сохраняет Font в указанный формат. |

### См. также

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


