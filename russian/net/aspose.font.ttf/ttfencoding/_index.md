---
title: "Класс TtfEncoding"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Ttf.TtfEncoding. Представляет кодировку шрифта TTF"
type: docs
weight: 890
url: /ru/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Представляет кодировку шрифта TTF.

```csharp
public class TtfEncoding : IFontEncoding
```

## Методы

| Имя | Описание |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | Реализация DecodeToGlyphId шрифта TTF находит таблицу Unicode и возвращает идентификатор глифа для символа Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Параметризованная версия позволяет использовать конкретную таблицу CMap (не Unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Кодирует глиф. Для шрифтов TTF код символа — Unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Декодирует идентификатор глифа в Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Декодирует Unicode и возвращает идентификатор глифа. |

### См. также

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


