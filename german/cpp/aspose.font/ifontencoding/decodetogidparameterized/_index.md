---
title: "Aspose::Font::IFontEncoding::DecodeToGidParameterized-Methode"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontEncoding::DecodeToGidParameterized-Methode. Parametrisierte Dekodiermethode in C++."
type: docs
weight: 200
url: /de/cpp/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding::DecodeToGidParameterized method


Parametrisierte Dekodiermethode.

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implementierung des [IEncodingParameters](../../iencodingparameters/) Interfaces. |
| charCode | uint32_t | Zeichencode, um den Glyph-Bezeichner zu erhalten. |

### ReturnValue

Glyph‑Bezeichner, der zum übergebenen Zeichencode gehört.
## Hinweise


Einige Schriftarten können mehrere Codierungsalgorithmen/Karten haben. Daher wird das [IEncodingParameters](../../iencodingparameters/) Interface verwendet, um konkrete Schriftcodierungsparameter zu erstellen.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../iencodingparameters/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
