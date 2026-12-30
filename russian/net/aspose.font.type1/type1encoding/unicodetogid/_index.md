---
title: "Type1Encoding.UnicodeToGid"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод Type1Encoding. Возвращает GlyphId для Unicode. Или notdef, если шрифт не содержит глиф для данного Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 — это имя глифа, экземпляр класса GlyphStringId. Идентификатор TTF — это целочисленный индекс, экземпляр класса GlyphUInt32Id."
type: docs
weight: 60
url: /ru/net/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding.UnicodeToGid method

Возвращает GlyphId для Unicode. Или notdef, если шрифт не содержит глиф для данного Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) класса. Идентификатор TTF — это целочисленный индекс, экземпляр ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) класса.

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unicode | UInt32 | Unicode для получения идентификатора глифа. |

### Возвращаемое значение

Идентификатор глифа, связанный с переданным Unicode.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Type1Encoding](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


