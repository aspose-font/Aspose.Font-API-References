---
title: "Aspose::Font::Cff::CffEncoding::GidToUnicode metod"
linktitle: "GidToUnicode"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffEncoding::GidToUnicode metod. Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för ett tecken, som beror på fonttyp. CFF Font‑glyph‑id kan vara en instans av (GlyphStringId)-klassen eller (GlyphUInt32Id)-klassen i C++."
type: docs
weight: 800
url: /sv/cpp/aspose.font.cff/cffencoding/gidtounicode/
---
## CffEncoding::GidToUnicode method


Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för ett tecken, som beror på fonttyp. CFF [Font](../../../aspose.font/font/) glyph‑id kan vara en instans av ([GlyphStringId](../)) klass eller ([GlyphUInt32Id](../)) klass.

```cpp
uint32_t Aspose::Font::Cff::CffEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑identifierare för symbolen som ska avkodas. |

### ReturnValue

Unicode‑värde relaterat till det angivna glyph‑id‑et.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
