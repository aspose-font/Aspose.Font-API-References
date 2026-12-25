---
title: "Aspose::Font::IFontEncoding classe"
linktitle: "IFontEncoding"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::IFontEncoding classe. Définit une interface pour l'encodage de Font en C++."
type: docs
weight: 1400
url: /fr/cpp/aspose.font/ifontencoding/
---
## IFontEncoding class


Définit une interface pour l'encodage de [Font](../font/).

```cpp
class IFontEncoding : public virtual System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [DecodeToGid](./decodetogid/)(uint32_t) | Décode un code de caractère et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de [Type1](../../aspose.font.type1/) est un nom de glyphe, instance de la classe ([GlyphStringId](../)). L'identifiant de TTF est un indice entier, instance de la classe ([GlyphUInt32Id](../)). Remarque : le code de caractère n'est pas nécessairement un Unicode. Le code de caractère est un indice de caractère dans la "table" d'encodage de [Font](../font/). |
| virtual [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) | Méthode de décodage paramétrée. |
| virtual [Encode](./encode/)(uint32_t, uint32_t) | Encode le glyphe. Pour les polices TTF, le charCode est Unicode. |
| virtual [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Décode Gid en Unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de [Type1](../../aspose.font.type1/) est un nom de glyphe, instance de la classe ([GlyphStringId](../)). L'identifiant de TTF est un indice entier, instance de la classe ([GlyphUInt32Id](../)). |
| virtual [UnicodeToGid](./unicodetogid/)(uint32_t) | Décode un Unicode et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de [Type1](../../aspose.font.type1/) est un nom de glyphe, instance de la classe ([GlyphStringId](../)). L'identifiant de TTF est un indice entier, instance de la classe ([GlyphUInt32Id](../)). |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
