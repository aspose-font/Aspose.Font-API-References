---
title: "Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized metod"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized metod. Parametriserad avkodningsmetod. Stöds inte för CFF Font‑typ i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.cff/cffencoding/decodetogidparameterized/
---
## CffEncoding::DecodeToGidParameterized method


Parametriserad avkodningsmetod. Stöds inte för CFF [Font](../../../aspose.font/font/) typ.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implementering av [IEncodingParameters](../../../aspose.font/iencodingparameters/)‑gränssnittet. |
| charCode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till angiven charCode.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
