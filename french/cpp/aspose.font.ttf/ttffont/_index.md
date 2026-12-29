---
title: "Aspose::Font::Ttf::TtfFont class"
linktitle: "TtfFont"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Ttf::TtfFont class. Représente la police TrueType (TTF) en C++."
type: docs
weight: 600
url: /fr/cpp/aspose.font.ttf/ttffont/
---
## TtfFont class


Représente la [Font](../../aspose.font/font/) TrueType (TTF).

```cpp
class TtfFont : public Aspose::Font::Font
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | Convertit la [Font](../../aspose.font/font/) en un autre format. |
| [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) override | Convertit la police dans un autre format en utilisant les options de conversion spécifiées. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) | Convertit la [Font](../../aspose.font/font/) en un autre format avec un jeu de caractères limité. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) | Convertit la police dans un autre format avec un jeu de caractères limité en utilisant les options de conversion spécifiées. |
| virtual [get_CffFont](./get_cfffont/)() | Obtient la [Font](../../aspose.font/font/) CFF si elle est présente. |
| [get_Encoding](./get_encoding/)() override | Obtient l'encodage de la [Font](../../aspose.font/font/). |
| [get_FontDefinition](./get_fontdefinition/)() override | Obtient la définition de la [Font](../../aspose.font/font/). |
| [get_FontFamily](./get_fontfamily/)() override | Obtient ou définit la famille de la [Font](../../aspose.font/font/). |
| [get_FontName](./get_fontname/)() override | Obtient ou définit le nom de la face de la [Font](../../aspose.font/font/). |
| [get_FontNames](./get_fontnames/)() override | Obtient les noms de la [Font](../../aspose.font/font/). |
| [get_FontStyle](./get_fontstyle/)() override | Obtient le style de la [Font](../../aspose.font/font/). Il s'agit d'une valeur calculée et représentée sous forme de type généralisé. |
| [get_FontType](./get_fonttype/)() override | Obtient le type de la [Font](../../aspose.font/font/). Retourne la valeur [FontType.TTF](../../aspose.font/fonttype/). |
| [get_GlyphIdType](./get_glyphidtype/)() override | Obtient la spécification du type d'ID de glyphe. |
| [get_IsSymbolic](./get_issymbolic/)() | Renvoie vrai si le [Font](../../aspose.font/font/) est symbolique. |
| [get_Metrics](./get_metrics/)() override | Obtient les métriques du [Font](../../aspose.font/font/). |
| [get_NumGlyphs](./get_numglyphs/)() override | Obtient le nombre de glyphes dans le [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | Obtient les noms Postscript du [Font](../../aspose.font/font/). |
| [get_Style](./get_style/)() override | Obtient ou définit le style du [Font](../../aspose.font/font/). Il s'agit d'une valeur chaîne brute fournie par le fichier [Font](../../aspose.font/font/). |
| virtual [get_TtfTables](./get_ttftables/)() | Obtient les tables TTF. |
| [GetAllGlyphIds](./getallglyphids/)() override | Renvoie un tableau de tous les identifiants de glyphes disponibles dans le [Font](../../aspose.font/font/). L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe du [Font](../../aspose.font/font/) TTF peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'un [Font](../../aspose.font/font/) CFF, les structures CFF sont utilisées pour adresser les glyphes par leur nom. |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Renvoie le glyphe par son identifiant. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe du [Font](../../aspose.font/font/) TTF peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'un [Font](../../aspose.font/font/) CFF, les structures CFF sont utilisées pour adresser les glyphes par leur nom. |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | Renvoie le glyphe par son nom. L'adressage des glyphes par nom (chaîne) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'un [Font](../../aspose.font/font/) CFF, les structures CFF sont utilisées pour adresser les glyphes par leur nom. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | Renvoie le glyphe par son identifiant. |
| virtual [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Obtient un glyphe à partir de l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes passée avec les composants de ce glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe du [Font](../../aspose.font/font/) TTF peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'un [Font](../../aspose.font/font/) CFF, les structures CFF sont utilisées pour adresser les glyphes par leur nom. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Obtient un glyphe à partir du nom de glyphe fourni et remplit la liste d'identifiants de glyphes passée avec les composants de ce glyphe. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Obtient un glyphe à partir de l'index de glyphe fourni et remplit la liste d'identifiants de glyphes passée avec les composants de ce glyphe. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Obtenir la représentation des glyphes pour le texte. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | Obtient ou définit la famille de la [Font](../../aspose.font/font/). |
| [set_FontName](./set_fontname/)(System::String) override | Obtient ou définit le nom de la face de la [Font](../../aspose.font/font/). |
| [set_Style](./set_style/)(System::String) override | Obtient ou définit le style du [Font](../../aspose.font/font/). Il s'agit d'une valeur chaîne brute fournie par le fichier [Font](../../aspose.font/font/). |
## Voir aussi

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
