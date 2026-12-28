---
title: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized metod"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized metod. Den parametriserade versionen tillåter att använda en specifik CMap‑tabell (inte unicode) i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.ttf/ttfencoding/decodetogidparameterized/
---
## TtfEncoding::DecodeToGidParameterized method


Parametriserad version tillåter att använda en specifik CMap‑tabell (inte unicode).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implementering av [IEncodingParameters](../../../aspose.font/iencodingparameters/)‑gränssnittet. |
| charCode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den angivna teckenkoden.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
