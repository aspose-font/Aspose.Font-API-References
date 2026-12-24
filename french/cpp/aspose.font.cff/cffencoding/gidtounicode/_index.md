---
title: "Méthode Aspose::Font::Cff::CffEncoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font pour C++"
description: "Méthode Aspose::Font::Cff::CffEncoding::GidToUnicode. Décode le Gid en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF Font peut être une instance de la classe (GlyphStringId) ou de la classe (GlyphUInt32Id) en C++."
type: docs
weight: 800
url: /fr/cpp/aspose.font.cff/cffencoding/gidtounicode/
---
## CffEncoding::GidToUnicode method


Décode le Gid en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Le glyphe id CFF [Font](../../../aspose.font/font/) peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Cff::CffEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identifiant du glyphe du symbole à décoder. |

### ReturnValue

Valeur Unicode liée à l'identifiant du glyphe fourni.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
