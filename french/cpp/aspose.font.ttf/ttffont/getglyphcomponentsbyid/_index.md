---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById méthode"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById méthode. Obtient un glyphe à partir de l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe de la police TTF peut être une instance de la classe (GlyphStringId) ou de la classe (GlyphUInt32Id). L'adressage de glyphe par nom (string) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une police CFF, les structures CFF sont utilisées pour adresser les glyphes par nom en C++."
type: docs
weight: 1900
url: /fr/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtient un glyphe à partir de l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe de la [Font](../../../aspose.font/font/) TTF peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)). L'adressage de glyphe par nom (string) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une [Font](../../../aspose.font/font/) CFF, les structures CFF sont utilisées pour adresser les glyphes par nom.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identifiant du glyphe. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste des identifiants de glyphes à remplir. |
## Remarques


Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants de glyphes.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtient un glyphe à partir du nom de glyphe fourni et remplit la liste d'identifiants de glyphes passée avec les composants de ce glyphe.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| glyphName | const System::String\& | Nom du glyphe. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste des identifiants de glyphes à remplir. |
## Remarques


Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants de glyphes.

## Voir aussi

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtient un glyphe à partir de l'index de glyphe fourni et remplit la liste d'identifiants de glyphes passée avec les composants de ce glyphe.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| id | const uint32_t\& | Indice du glyphe. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Liste des identifiants de glyphes à remplir. |
## Remarques


Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants de glyphes.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
