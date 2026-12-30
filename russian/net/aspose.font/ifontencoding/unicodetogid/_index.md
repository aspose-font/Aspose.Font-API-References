---
title: "IFontEncoding.UnicodeToGid"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontEncoding. Декодирует юникод и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 — имя глифа, экземпляр класса GlyphStringId. Идентификатор TTF — целочисленный индекс, экземпляр класса GlyphUInt32Id."
type: docs
weight: 50
url: /ru/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Декодирует юникод и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — имя глифа, экземпляр класса ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) . Идентификатор TTF — целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) .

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
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


