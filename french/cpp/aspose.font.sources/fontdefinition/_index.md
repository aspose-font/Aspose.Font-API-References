---
title: "Aspose::Font::Sources::FontDefinition classe"
linktitle: "FontDefinition"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Sources::FontDefinition classe. Représente la définition d'un ensemble de fichiers de police. Cette classe contient des champs qui ne sont pas liés aux données internes de la police. Ces champs décrivent le placement de la police et d'autres données nécessaires pour charger la police à partir d'une source de police (fichier, mémoire, etc.) en C++."
type: docs
weight: 300
url: /fr/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


Représente la définition d'un ensemble de fichiers [Font](../../aspose.font/font/). Cette classe contient des champs qui ne sont pas liés aux données internes de la police. Ces champs décrivent le placement de la police et d'autres données nécessaires pour charger la police à partir d'une source de police (fichier, mémoire, etc.).

```cpp
class FontDefinition : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crée une définition [Font](../../aspose.font/font/) à fichier unique. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crée une définition [Font](../../aspose.font/font/) multi-fichiers. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crée une définition [Font](../../aspose.font/font/) multi-fichiers. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crée une définition [Font](../../aspose.font/font/) multi-fichiers. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crée une définition [Font](../../aspose.font/font/) multi-fichiers. |
| [get_FileDefinitions](./get_filedefinitions/)() const | Obtient la collection des définitions de fichiers. |
| virtual [get_FontName](./get_fontname/)() | Renvoie le nom [Font](../../aspose.font/font/). |
| virtual [get_FontNames](./get_fontnames/)() | Obtient les noms [Font](../../aspose.font/font/) sous forme de [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | Obtient le type [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | Obtient le nom postscript [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() const | Obtient les noms postscript [Font](../../aspose.font/font/) sous forme de [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Renvoie le [FontDefinition](./) pour le fichier de police et le type de police. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Renvoie [FontDefinition](./) pour la source du flux de police et le type de police. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
