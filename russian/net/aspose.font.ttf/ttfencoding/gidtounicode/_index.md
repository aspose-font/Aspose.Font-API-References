---
title: "TtfEncoding.GidToUnicode"
second_title: "Справочник API Aspose.Font для .NET"
description: "TtfEncoding метод. Декодирует glyph id в unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 — это экземпляр класса GlyphStringId, представляющий имя глифа. Идентификатор TTF — это экземпляр класса GlyphUInt32Id, представляющий целочисленный индекс."
type: docs
weight: 40
url: /ru/net/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding.GidToUnicode method

Декодирует идентификатор глифа в Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 является именем глифа, экземпляром класса ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) class. Идентификатор TTF — целочисленный индекс, экземпляром класса ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) class.

```csharp
public uint GidToUnicode(GlyphId glyphId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| glyphId | GlyphId | Идентификатор глифа символа для декодирования. |

### Возвращаемое значение

Значение Unicode, связанное с переданным идентификатором глифа.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


