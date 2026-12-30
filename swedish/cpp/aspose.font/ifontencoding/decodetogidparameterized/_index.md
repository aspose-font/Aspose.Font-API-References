---
title: "Aspose::Font::IFontEncoding::DecodeToGidParameterized‑metod"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontEncoding::DecodeToGidParameterized‑metod. Parametriserad avkodningsmetod i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding::DecodeToGidParameterized method


Parametriserad avkodningsmetod.

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implementering av [IEncodingParameters](../../iencodingparameters/)‑gränssnittet. |
| charCode | uint32_t | Teckenkod för att få glyph‑identifierare för. |

### ReturnValue

Glyph‑identifierare relaterad till den överförda teckenkoden.
## Anmärkningar


Vissa teckensnittstyper kan ha flera kodningsalgoritmer/kartor. Därför används [IEncodingParameters](../../iencodingparameters/)‑gränssnittet för att skapa konkreta teckensnittskodningsparametrar.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../iencodingparameters/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
