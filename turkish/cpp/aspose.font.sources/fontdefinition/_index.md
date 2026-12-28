---
title: "Aspose::Font::Sources::FontDefinition sınıfı"
linktitle: "FontDefinition"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Sources::FontDefinition sınıfı. Font dosya seti tanımını temsil eder. Bu sınıf, fontun iç verileriyle ilgili olmayan alanlar içerir. Bu alanlar, fontun konumunu ve C++'da bazı font kaynaklarından (dosya, bellek, vb.) fontu yüklemek için gereken diğer verileri açıklar."
type: docs
weight: 300
url: /tr/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


[Font](../../aspose.font/font/) dosya seti tanımını temsil eder. Bu sınıf, fontun iç verileriyle ilgili olmayan alanlar içerir. Bu alanlar, fontun konumunu ve bazı font kaynaklarından (dosya, bellek, vb.) fontu yüklemek için gereken diğer verileri açıklar.

```cpp
class FontDefinition : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Tek dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Çok dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Çok dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Çok dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Çok dosyalı bir [Font](../../aspose.font/font/) tanımı oluşturur. |
| [get_FileDefinitions](./get_filedefinitions/)() const | Dosya tanımları koleksiyonunu alır. |
| virtual [get_FontName](./get_fontname/)() | Döndürür [Font](../../aspose.font/font/) adını. |
| virtual [get_FontNames](./get_fontnames/)() | Alır [Font](../../aspose.font/font/) adlarını bir [MultiLanguageString](../../aspose.font/multilanguagestring/) olarak. |
| [get_FontType](./get_fonttype/)() const | Alır [Font](../../aspose.font/font/) tipini. |
| virtual [get_PostscriptName](./get_postscriptname/)() | Alır postscript [Font](../../aspose.font/font/) adını. |
| [get_PostscriptNames](./get_postscriptnames/)() const | Alır postscript [Font](../../aspose.font/font/) adlarını bir [MultiLanguageString](../../aspose.font/multilanguagestring/) olarak. |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Döndürür [FontDefinition](./) font dosyası ve font tipi için. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Döndürür [FontDefinition](./) font akış kaynağı ve font tipi için. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
