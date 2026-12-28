---
title: "Aspose::Font::Cff::CffEncoding::DecodeToGid metod"
linktitle: "DecodeToGid"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffEncoding::DecodeToGid metod. Hämtar Gid för den angivna charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. CFF‑fontens glyf‑id kan vara en instans av klassen (GlyphStringId) eller klassen (GlyphUInt32Id) i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding::DecodeToGid method


Hämtar Gid för den angivna charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyph‑id är ett unikt nummer för en glyf, vilket beror på teckensnittstypen. CFF [Font](../../../aspose.font/font/) glyf‑id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::DecodeToGid(uint32_t charCode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | uint32_t | Teckenkod (CID) för att få glyfid för. |

### ReturnValue

Glyfid relaterad till den angivna CID.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
