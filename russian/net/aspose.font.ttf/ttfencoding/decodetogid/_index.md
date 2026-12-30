---
title: "TtfEncoding.DecodeToGid"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод TtfEncoding. Реализация DecodeToGlyphId для шрифтов TTF ищет таблицу Unicode и возвращает идентификатор глифа для символа Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 является именем глифа, экземпляром класса GlyphStringId. Идентификатор TTF — целочисленный индекс, экземпляром класса GlyphUInt32Id."
type: docs
weight: 10
url: /ru/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

Реализация DecodeToGlyphId для шрифта TTF ищет таблицу Unicode и возвращает идентификатор глифа для символа Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 является именем глифа, экземпляром класса ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) class. Идентификатор TTF — целочисленный индекс, экземпляром класса ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) class.

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| unicode | UInt32 | Код символа для получения идентификатора глифа. |

### Возвращаемое значение

Идентификатор глифа, связанный с переданным кодом символа.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


