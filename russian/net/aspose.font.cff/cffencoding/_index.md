---
title: "Класс CffEncoding"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Cff.CffEncoding. Представляет кодирование шрифта CFF"
type: docs
weight: 20
url: /ru/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Представляет кодировку шрифта CFF.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Методы

| Имя | Описание |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Получает Gid для переданного charCode. Этот метод предназначен для CFF CIDFonts, где charCode должен быть действительным значением CID. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа шрифта CFF может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Параметризованный метод декодирования. Не поддерживается для типа шрифта CFF. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Кодирует глиф. Не поддерживается для типов шрифтов CFF. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Возвращает карту сопоставления имени и кода символа. Примечание: код символа не является юникодом. Код символа — это индекс символа в таблице кодирования шрифта "table". |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Возвращает карту сопоставления имени и кода символа. Примечание: код символа не является юникодом. Код символа — это индекс символа в таблице кодирования шрифта "table". |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Возвращает карту сопоставления имени и кода символа. Примечание: код символа не является юникодом. Код символа — это индекс символа в таблице кодирования шрифта "table". |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Получает имя для указанного SID. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Декодирует Gid в юникод. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа шрифта CFF может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Декодирует юникод и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа шрифта CFF может быть экземпляром класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |

### См. также

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


