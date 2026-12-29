---
title: "Aspose::Font::Sources::FontDefinition klass"
linktitle: "FontDefinition"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Sources::FontDefinition klass. Representerar definition av teckensnittfiluppsättning. Denna klass innehåller fält som inte är relaterade till teckensnittets interna data. Dessa fält beskriver teckensnittets placering och annan data som behövs för att läsa in teckensnittet från någon teckensnittskälla (fil, minne, etc) i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


Representerar definition av [Font](../../aspose.font/font/)‑filuppsättning. Denna klass innehåller fält som inte är relaterade till teckensnittets interna data. Dessa fält beskriver teckensnittets placering och annan data som behövs för att läsa in teckensnittet från någon teckensnittskälla (fil, minne, etc).

```cpp
class FontDefinition : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Skapar enkelfilsdefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Skapar flerfildefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Skapar flerfildefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Skapar flerfildefinition för [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Skapar flerfildefinition för [Font](../../aspose.font/font/). |
| [get_FileDefinitions](./get_filedefinitions/)() const | Hämtar samling av fildefinitioner. |
| virtual [get_FontName](./get_fontname/)() | Returnerar namn på [Font](../../aspose.font/font/). |
| virtual [get_FontNames](./get_fontnames/)() | Hämtar [Font](../../aspose.font/font/) namn som en [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | Hämtar typ av [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | Hämtar PostScript‑namn för [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() const | Hämtar PostScript‑namn för [Font](../../aspose.font/font/) som en [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Returnerar [FontDefinition](./) för teckensnittfil och teckensnittstyp. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Returnerar [FontDefinition](./) för teckensnittströmkälla och teckensnittstyp. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
