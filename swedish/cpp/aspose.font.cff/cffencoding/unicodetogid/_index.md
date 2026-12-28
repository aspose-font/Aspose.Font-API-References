---
title: "Aspose::Font::Cff::CffEncoding::UnicodeToGid metod"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffEncoding::UnicodeToGid metod. Avkodar en unicode och returnerar glyph‑id. Glyph‑id är ett unikt nummer för ett tecken, som beror på fonttyp. CFF Font‑glyph‑id kan vara en instans av (GlyphStringId)-klassen eller (GlyphUInt32Id)-klassen i C++."
type: docs
weight: 900
url: /sv/cpp/aspose.font.cff/cffencoding/unicodetogid/
---
## CffEncoding::UnicodeToGid method


Avkodar en unicode och returnerar glyph‑id. Glyph‑id är ett unikt nummer för ett tecken, som beror på fonttyp. CFF [Font](../../../aspose.font/font/) glyph‑id kan vara en instans av ([GlyphStringId](../)) klass eller ([GlyphUInt32Id](../)) klass.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::UnicodeToGid(uint32_t unicode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | uint32_t | Unicode för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna unicode‑n.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
