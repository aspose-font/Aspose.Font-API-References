---
title: "Класс TtfFont"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.Ttf.TtfFont класс. Представляет TrueType Font TTF."
type: docs
weight: 910
url: /ru/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Представляет шрифт TrueType (TTF).

```csharp
public class TtfFont : Font
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Получает CFF Font, если присутствует. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Получает кодировку шрифта. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Получает определение шрифта. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Получает или задает семейство шрифта. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Получает или задает имя гарнитуры шрифта. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Получает имена шрифта. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Получает функциональность сохранения шрифта. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Получает стиль шрифта. Это значение вычисляется и представляется в обобщённом типе. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Получает тип шрифта. Возвращает значение FontType.TTF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Доступ к глифам шрифта. Получает глифы и их идентификаторы. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Получает спецификацию типа идентификатора глифа. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Возвращает true, если шрифт символический. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Получает метрики шрифта. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Получает количество глифов в шрифте. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Получает имена Postscript Font. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Получает или задает стиль шрифта. Это необработанное строковое значение, предоставляемое файлом шрифта. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Получает таблицы TTF. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Преобразует Font в другой формат. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Преобразует font в другой формат, используя указанные параметры конвертации. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Преобразует Font в другой формат с ограниченным набором символов |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Преобразует font в другой формат с ограниченным набором символов, используя указанные параметры конвертации. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Возвращает массив всех идентификаторов глифов, доступных в Font. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF Font может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). Адресация глифов по имени (строка) поддерживается для TTF Fonts через сопоставление таблицы Post. В случае наличия CFF Font используются структуры CFF для адресации глифов по имени. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF Font может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). Адресация глифов по имени (строка) поддерживается для TTF Fonts через сопоставление таблицы Post. В случае наличия CFF Font используются структуры CFF для адресации глифов по имени. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Возвращает глиф по имени глифа. Адресация глифов по имени (строка) поддерживается для TTF fonts через сопоставление таблицы Post. В случае наличия CFF Font используются структуры CFF для адресации глифов по имени. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Возвращает глиф по идентификатору глифа. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF Font может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). Адресация глифов по имени (строка) поддерживается для TTF Font через сопоставление таблицы Post. В случае наличия CFF Font используются структуры CFF для адресации глифов по имени. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Получает глиф по переданному имени глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Получает глиф по переданному индексу глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Получить представление глифов для текста. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Сохраняет Font в оригинальном формате. |
| virtual [Save](../../aspose.font/font/save/)(string) | Сохраняет Font в оригинальном формате. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Сохраняет Font в указанный формат. |

### См. также

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


