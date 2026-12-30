---
title: "Méthode Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized méthode. Méthode de décodage paramétrée. Non prise en charge pour le type de police CFF en C++."
type: docs
weight: 200
url: /fr/cpp/aspose.font.cff/cffencoding/decodetogidparameterized/
---
## CffEncoding::DecodeToGidParameterized method


Méthode de décodage paramétrée. Non prise en charge pour le type CFF [Font](../../../aspose.font/font/).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implémentation de l'[IEncodingParameters](../../../aspose.font/iencodingparameters/) interface. |
| charCode | uint32_t | Code de caractère pour obtenir l'identifiant du glyphe. |

### ReturnValue

Identifiant de glyphe lié au charCode fourni.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
