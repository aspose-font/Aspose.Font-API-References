---
title: "CffEncoding.DecodeToGid"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод CffEncoding. Получает Gid для переданного charCode. Этот метод предназначен для CFF CIDFonts, где charCode должен быть допустимым значением CID. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа в шрифте CFF может быть экземпляром класса GlyphStringId или класса GlyphUInt32Id."
type: docs
weight: 10
url: /ru/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Получает Gid для переданного charCode. Этот метод предназначен для CFF CIDFonts, где charCode должен быть допустимым значением CID. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа в шрифте CFF может быть экземпляром класса ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) или класса ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| charCode | UInt32 | Код символа (CID), для которого требуется получить идентификатор глифа. |

### Возвращаемое значение

Идентификатор глифа, связанный с переданным CID.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


