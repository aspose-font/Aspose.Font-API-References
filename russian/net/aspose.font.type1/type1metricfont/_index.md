---
title: "Класс Type1MetricFont"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Type1.Type1MetricFont. Реализация шрифта Type1 по метрикам. Этот шрифт type1 создаётся только на основе метрик. Функции получения глифов и некоторые другие, требующие реального шрифта, не разрешены; такие функции бросают исключение Type1NotSupportedException. Другие свойства FontName, Weight, Metrics и Encoding берутся из файла метрик."
type: docs
weight: 1520
url: /ru/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Реализация метрического шрифта Type1. Этот шрифт type1 создаётся только с использованием метрик. Функции получения глифов и некоторые другие, требующие реального шрифта, не допускаются; недопустимые функции бросают исключение Type1NotSupportedException. Другие свойства (FontName, Weight, Metrics и Encoding) берутся из файла метрик.

```csharp
public class Type1MetricFont : Type1Font
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | Кодировка определяется в файле метрик. StandardAdobeEncoding: кодировка заполняется автоматически. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Получает определение шрифта. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Получает семейство шрифта. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Получает имя шрифта. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Получает имена шрифта. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Получает функциональность сохранения шрифта. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Получает стиль шрифта. Это значение вычисляется и представляется в обобщённом типе. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Получает тип шрифта. Возвращает значение FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Доступ к глифам шрифта. Получает глифы и их идентификаторы. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Спецификация типа идентификатора глифа. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Получает метрики шрифта. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Получает количество глифов в шрифте. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Получает имена postscript шрифта. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Получает стиль шрифта. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Преобразует Font в другой формат. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Преобразует font в другой формат, используя указанные параметры конвертации. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Возвращает все идентификаторы глифов, доступные в шрифте. Не поддерживается для типа `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Возвращает глиф по идентификатору глифа. Не поддерживается для типа `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Возвращает глиф по идентификатору глифа. Не поддерживается для типа `Type1MetricFont`. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Возвращает глиф по идентификатору глифа. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Получает представление глифов для текста. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Сохраняет Font в оригинальном формате. |
| virtual [Save](../../aspose.font/font/save/)(string) | Сохраняет Font в оригинальном формате. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Сохраняет Font в указанный формат. |

## Примеры

Примечание: Если файл метрик определяет кодировку как "FontSpecific", пользователь должен предоставить конкретную кодировку следующим образом:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u\"space\", u\"a1\", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u\"ZapfDingbats\", zapfDingbatsEncoding);

### См. также

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


