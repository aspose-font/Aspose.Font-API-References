---
title: "Класс Type1Encoding"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Type1.Type1Encoding. Представляет кодировку шрифта Type1."
type: docs
weight: 1490
url: /ru/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Представляет кодировку шрифта Type1.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Методы

| Имя | Описание |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Декодирует Gid в Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Параметризованный метод декодирования. Не поддерживается для шрифтов Type1. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Кодирует глиф. Для шрифтов TTF код символа — Unicode. Не поддерживается для шрифтов Type1. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Возвращает карту сопоставления имени и кода символа. Примечание: код символа не является юникодом. Код символа — это индекс символа в таблице кодирования шрифта "table". |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Декодирует Gid в Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Возвращает GlyphId для Unicode. Или notdef, если шрифт не содержит глифа для данного Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### См. также

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


