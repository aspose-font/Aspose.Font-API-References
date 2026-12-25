---
title: "Méthode Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font pour C++"
description: "Méthode Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized. La version paramétrée permet d'utiliser une table CMap spécifique (non Unicode) en C++."
type: docs
weight: 200
url: /fr/cpp/aspose.font.ttf/ttfencoding/decodetogidparameterized/
---
## TtfEncoding::DecodeToGidParameterized method


La version paramétrée permet d'utiliser une table CMap spécifique (pas unicode).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implémentation de l'[IEncodingParameters](../../../aspose.font/iencodingparameters/) interface. |
| charCode | uint32_t | Code de caractère pour obtenir l'identifiant du glyphe. |

### ReturnValue

Identifiant du glyphe lié au code de caractère fourni.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
