---
title: "Classe Aspose::Font::Sources::FontDefinition"
linktitle: "FontDefinition"
second_title: "Aspose.Font per C++"
description: "Classe Aspose::Font::Sources::FontDefinition. Rappresenta la definizione del set di file Font. Questa classe contiene campi che non sono correlati ai dati interni del font. Questi campi descrivono il posizionamento del font e altri dati necessari per caricare il font da una qualche fonte di font (file, memoria, ecc.) in C++."
type: docs
weight: 300
url: /it/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


Rappresenta la definizione del set di file di [Font](../../aspose.font/font/). Questa classe contiene campi che non sono correlati ai dati interni del font. Questi campi descrivono il posizionamento del font e altri dati necessari per caricare il font da una qualche fonte di font (file, memoria, ecc.).

```cpp
class FontDefinition : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a file singolo. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a più file. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a più file. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a più file. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Crea una definizione di [Font](../../aspose.font/font/) a più file. |
| [get_FileDefinitions](./get_filedefinitions/)() const | Ottiene la collezione delle definizioni dei file. |
| virtual [get_FontName](./get_fontname/)() | Restituisce il nome di [Font](../../aspose.font/font/). |
| virtual [get_FontNames](./get_fontnames/)() | Ottiene i nomi di [Font](../../aspose.font/font/) come un [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | Ottiene il tipo di [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | Ottiene il nome postscript di [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() const | Ottiene i nomi postscript di [Font](../../aspose.font/font/) come un [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Restituisce [FontDefinition](./) per il file del font e il tipo di font. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Restituisce [FontDefinition](./) per la sorgente dello stream del font e il tipo di font. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
