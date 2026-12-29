---
title: "Méthode Aspose::Font::Type1::Type1Encoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font pour C++"
description: "Méthode Aspose::Font::Type1::Type1Encoding::GidToUnicode. Décode Gid en Unicode. L'id de Type1''s est un nom de glyphe, instance de la classe (GlyphStringId). L'id de TTF''s est un indice entier, instance de la classe (GlyphUInt32Id) en C++."
type: docs
weight: 500
url: /fr/cpp/aspose.font.type1/type1encoding/gidtounicode/
---
## Type1Encoding::GidToUnicode method


Décode Gid en Unicode. L'id de [Type1](../../) est un nom de glyphe, instance de la classe ([GlyphStringId](../)). L'id de TTF est un indice entier, instance de la classe ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Type1::Type1Encoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identifiant du glyphe du symbole à décoder. |

### ReturnValue

Valeur Unicode liée à l'identifiant du glyphe fourni.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
