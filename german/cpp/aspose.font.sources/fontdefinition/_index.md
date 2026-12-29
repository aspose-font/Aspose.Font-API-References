---
title: "Aspose::Font::Sources::FontDefinition Klasse"
linktitle: "FontDefinition"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Sources::FontDefinition Klasse. Stellt die Definition eines Font-Dateisatzes dar. Diese Klasse enthält Felder, die nicht mit internen Font-Daten zusammenhängen. Diese Felder beschreiben die Platzierung des Fonts und weitere Daten, die zum Laden des Fonts aus einer Font-Quelle (Datei, Speicher usw.) in C++ erforderlich sind."
type: docs
weight: 300
url: /de/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


Stellt die [Font](../../aspose.font/font/) Dateisatzdefinition dar. Diese Klasse enthält Felder, die nicht mit internen Font-Daten zusammenhängen. Diese Felder beschreiben die Platzierung des Fonts und weitere Daten, die zum Laden des Fonts aus einer Font-Quelle (Datei, Speicher usw.) benötigt werden.

```cpp
class FontDefinition : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Erstellt eine eindateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Erstellt eine mehrdateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Erstellt eine mehrdateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Erstellt eine mehrdateige [Font](../../aspose.font/font/) Definition. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Erstellt eine mehrdateige [Font](../../aspose.font/font/) Definition. |
| [get_FileDefinitions](./get_filedefinitions/)() const | Liefert die Sammlung von Dateidefinitionen. |
| virtual [get_FontName](./get_fontname/)() | Gibt den Namen des [Font](../../aspose.font/font/) zurück. |
| virtual [get_FontNames](./get_fontnames/)() | Liefert die Namen des [Font](../../aspose.font/font/) als [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | Liefert den Typ des [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | Liefert den PostScript-Namen des [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() const | Liefert die PostScript-Namen des [Font](../../aspose.font/font/) als [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Gibt die [FontDefinition](./) für Font-Datei und Font-Typ zurück. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Gibt die [FontDefinition](./) für Font-Streamquelle und Font-Typ zurück. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
