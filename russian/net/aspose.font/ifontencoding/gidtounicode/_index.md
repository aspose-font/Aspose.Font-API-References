---
title: "IFontEncoding.GidToUnicode"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontEncoding. Декодирует Gid в Unicode. Идентификатор глифа (Glyph id) — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 — это экземпляр класса GlyphStringId, представляющий имя глифа. Идентификатор TTF — это целочисленный индекс, экземпляр класса GlyphUInt32Id."
type: docs
weight: 40
url: /ru/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Декодирует Gid в Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) класса. Идентификатор TTF — это целочисленный индекс, экземпляр ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) класса.

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| gid | GlyphId | Идентификатор глифа символа для декодирования. |

### Возвращаемое значение

Значение Unicode, связанное с переданным идентификатором глифа.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


