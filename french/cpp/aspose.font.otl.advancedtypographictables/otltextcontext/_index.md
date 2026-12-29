---
title: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext"
linktitle: "OtlTextContext"
second_title: "Aspose.Font pour C++"
description: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext. Représente le contexte du texte dans le cadre du traitement OpenType Layout en C++."
type: docs
weight: 1200
url: /fr/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Représente le contexte du texte dans le cadre du traitement OpenType Layout.

```cpp
class OtlTextContext : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Conçu pour contenir les résultats de l'analyse Bidi du texte d'entrée. |
| [get_CurrentFeature](./get_currentfeature/)() const | Référence sur la fonctionnalité appliquée à la police à l'instant présent. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Renvoie la police qui est propriétaire du contexte OpenType Layout actuel. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Cette variable doit être définie au cas où des recherches GPOS auraient été appliquées simultanément à un glyphe. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Définit le traitement du calcul de la largeur du glyphe de la marque. Si vrai, la largeur de la marque est considérée comme 0, sinon la largeur avancée du glyphe doit être utilisée. Considérer la largeur de la marque comme 0 pour les recherches de positionnement peut avoir du sens pour les langues arabe et syriaque. |
| [get_IsOtlFont](./get_isotlfont/)() const | Détecte si le support [Otl](../../aspose.font.otl/) peut être fourni pour le texte du contexte. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Renvoie le texte d'entrée. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Référence sur la fonctionnalité appliquée à la police à l'instant présent. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Cette variable doit être définie au cas où des recherches GPOS auraient été appliquées simultanément à un glyphe. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Définit la variable IsMarksWithZero. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
