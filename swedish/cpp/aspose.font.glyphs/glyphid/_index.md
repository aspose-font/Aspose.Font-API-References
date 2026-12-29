---
title: "Aspose::Font::Glyphs::GlyphId klass"
linktitle: "GlyphId"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Glyphs::GlyphId klass. Representerar glyf‑id:n, tillgängliga i Font. Glyfid är ett unikt nummer för en glyf, som är beroende av fonttypen. Till exempel: Type1:s id är ett glyfnamn, en instans av (GlyphStringId) klass. TTF:s id är ett heltalsindex, en instans av (GlyphUInt32Id) klass i C++."
type: docs
weight: 500
url: /sv/cpp/aspose.font.glyphs/glyphid/
---
## GlyphId class


Representerar glyf‑id:n, tillgängliga i [Font](../../aspose.font/font/). [Glyph](../glyph/) id är ett unikt nummer för en glyf, som är beroende av fonttypen. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyfnamn, en instans av ([GlyphStringId](../glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([GlyphUInt32Id](../glyphuint32id/)) klass.

```cpp
class GlyphId : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [CompareTo](./compareto/)(System::SharedPtr\<GlyphId\>) |  |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | Returnerar true om två glyfid inte är lika. |
| virtual [GetHashCode](./gethashcode/)() const | Returnerar hashkod för objektet. |
| virtual [ToGlyphStringId](./toglyphstringid/)() | Virtuell kastning till [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) överskuggar för att returnera en instans. |
| virtual [ToGlyphUInt32Id](./toglyphuint32id/)() | Virtuell kastning till [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) överskuggar för att returnera en instans. |
| virtual [ToString](./tostring/)() const | Returnerar strängrepresentationen av glyfid. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
