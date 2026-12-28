---
title: "Класс Font"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Font. Представляет базовый класс Font"
type: docs
weight: 310
url: /ru/net/aspose.font/font/
---
## Font class

Представляет базовый класс Font.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Получает кодировку шрифта. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Получает определение шрифта. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Получает или задает семейство шрифта. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Получает или задает имя гарнитуры шрифта. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Получает имена шрифта. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Получает функциональность сохранения шрифта. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Получает стиль шрифта. Это значение вычисляется и представляется в обобщённом типе. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Получает тип шрифта. Type1, TrueType и т.д. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Доступ к глифам шрифта. Получает глифы и их идентификаторы. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Спецификация типа идентификатора глифа. Для потребителей, которым необходимо знать реальный тип 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Получает метрики шрифта. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Получает количество глифов в шрифте. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Получает имена postscript шрифта. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Получает или задает стиль шрифта. Это необработанное строковое значение, предоставляемое файлом шрифта. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Открывает шрифт, используя объект FontDefinition. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Открывает шрифт, используя тип шрифта и массив байтов данных шрифта. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Открывает шрифт, используя тип шрифта и источник потока. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Открывает шрифт, используя тип шрифта и имя файла шрифта. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Преобразует Font в другой формат. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Преобразует font в другой формат, используя указанные параметры конвертации. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Возвращает все идентификаторы глифов, доступные в шрифте. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class. Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) class. |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. GlyphId — производный объект. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class. Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) class. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Получает представление глифов для текста. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Сохраняет Font в оригинальном формате. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Сохраняет Font в оригинальном формате. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Сохраняет Font в указанный формат. |

### См. также

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


