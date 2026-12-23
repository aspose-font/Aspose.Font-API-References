---
title: "Aspose::Font::Sources::FontDefinition class"
linktitle: "FontDefinition"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Sources::FontDefinition 类。表示字体文件集定义。此类包含与字体内部数据无关的字段。这些字段描述字体的放置位置以及在 C++ 中从某些字体源（文件、内存等）加载字体所需的其他数据。"
type: docs
weight: 300
url: /zh/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


表示 [Font](../../aspose.font/font/) 文件集定义。此类包含与字体内部数据无关的字段。这些字段描述字体的放置位置以及从某些字体源（文件、内存等）加载字体所需的其他数据。

```cpp
class FontDefinition : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | 创建单文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | 创建多文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | 创建多文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | 创建多文件 [Font](../../aspose.font/font/) 定义。 |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | 创建多文件 [Font](../../aspose.font/font/) 定义。 |
| [get_FileDefinitions](./get_filedefinitions/)() const | 获取文件定义集合。 |
| virtual [get_FontName](./get_fontname/)() | 返回 [Font](../../aspose.font/font/) 名称。 |
| virtual [get_FontNames](./get_fontnames/)() | 获取 [Font](../../aspose.font/font/) 名称，作为 [MultiLanguageString](../../aspose.font/multilanguagestring/)。 |
| [get_FontType](./get_fonttype/)() const | 获取 [Font](../../aspose.font/font/) 类型。 |
| virtual [get_PostscriptName](./get_postscriptname/)() | 获取 PostScript [Font](../../aspose.font/font/) 名称。 |
| [get_PostscriptNames](./get_postscriptnames/)() const | 获取 PostScript [Font](../../aspose.font/font/) 名称，作为 [MultiLanguageString](../../aspose.font/multilanguagestring/)。 |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | 返回用于字体文件和字体类型的 [FontDefinition](./)。 |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | 返回 [FontDefinition](./) 用于字体流源和字体类型。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
