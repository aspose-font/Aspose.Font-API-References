---
title: "IGlyphAccessor.GetGlyphById"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IGlyphAccessor. Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. GlyphId — производный объект. Например, идентификатор Type1s — это экземпляр имени глифа класса GlyphStringId. Идентификатор TTFs — это экземпляр целочисленного индекса класса GlyphUInt32Id."
type: docs
weight: 30
url: /ru/net/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor.GetGlyphById method

Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. GlyphId — производный объект. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../glyphstringid/)). Идентификатор TTF — целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../glyphuint32id/)).

```csharp
public Glyph GetGlyphById(GlyphId id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | GlyphId | идентификатор глифа. |

### Возвращаемое значение

Глиф

### См. также

* class [Glyph](../../glyph/)
* class [GlyphId](../../glyphid/)
* interface [IGlyphAccessor](../)
* namespace [Aspose.Font.Glyphs](../../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../../)


