---
title: "Classe Aspose::Font::Cff::CffEncoding"
linktitle: "CffEncoding"
second_title: "Aspose.Font pour C++"
description: "Classe Aspose::Font::Cff::CffEncoding. Représente l'encodage de police CFF en C++."
type: docs
weight: 100
url: /fr/cpp/aspose.font.cff/cffencoding/
---
## CffEncoding class


Représente l'encodage CFF [Font](../../aspose.font/font/).

```cpp
class CffEncoding : public Aspose::Font::IFontEncoding,
                    public Aspose::Font::ISupportsNameAddressing
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | Obtient le Gid pour le charCode fourni. Cette méthode est conçue pour les CFF CIDFonts, où le charCode doit être une valeur CID valide. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Le glyph id CFF [Font](../../aspose.font/font/) peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Méthode de décodage paramétrée. Non prise en charge pour le type CFF [Font](../../aspose.font/font/). |
| [Encode](./encode/)(uint32_t, uint32_t) override | Encode le glyphe. Non pris en charge pour les types CFF [Font](../../aspose.font/font/). |
| [GetNameToCharCodeIndex](./getnametocharcodeindex/)() override | Renvoie la table de correspondance nom → code de caractère. Remarque : le code de caractère n'est pas un Unicode. Le code de caractère est un indice de caractère dans l'encodage [Font](../../aspose.font/font/) "table". |
| [GetNameToGidIndex](./getnametogidindex/)() | Renvoie la table de correspondance nom → code de caractère. Remarque : le code de caractère n'est pas un Unicode. Le code de caractère est un indice de caractère dans l'encodage [Font](../../aspose.font/font/) "table". |
| [GetNameToSidIndex](./getnametosidindex/)() | Renvoie la table de correspondance nom → code de caractère. Remarque : le code de caractère n'est pas un Unicode. Le code de caractère est un indice de caractère dans l'encodage [Font](../../aspose.font/font/) "table". |
| [GetSidName](./getsidname/)(int32_t) | Obtient le nom pour le SID spécifié. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Décode le Gid en Unicode. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Le glyph id CFF [Font](../../aspose.font/font/) peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Décode un Unicode et renvoie l'identifiant de glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Le glyph id CFF [Font](../../aspose.font/font/) peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). |
## Voir aussi

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Class [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
