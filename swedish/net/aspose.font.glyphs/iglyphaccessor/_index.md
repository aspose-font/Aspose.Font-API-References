---
title: "Gränssnitt IGlyphAccessor"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Glyphs.IGlyphAccessor gränssnitt. Definierar funktionalitet för att hämta specificerade glyfid-identifierare och glyfer"
type: docs
weight: 500
url: /sv/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Definierar funktionalitet för att hämta angivna glyfid‑identifierare och glyfer.

```csharp
public interface IGlyphAccessor
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Specifikation av glyfid-typ. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Returnerar alla glyfid:n, tillgängliga i teckensnittet. Glyfid är ett unikt nummer för ett glyf, som är beroende av teckensnittstypen. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../glyphuint32id/)) klass. |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Returnerar glyf efter glyfid. Glyfid är ett unikt nummer för ett glyf, som är beroende av teckensnittstypen. GlyphId – härlett objekt. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../glyphuint32id/)) klass. |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Hämta glyph‑representation för text. |

### Se även

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


