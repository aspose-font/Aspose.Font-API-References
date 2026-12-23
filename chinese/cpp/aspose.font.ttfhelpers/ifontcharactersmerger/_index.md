---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger 类"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger 类。声明用于合并 TrueType 字体的辅助功能。作为参数传入的 font1 被视为主字体。这意味着许多与最终合并字体相关的特性，如度量、编码结构等，都将从此主字体中获取（在 C++ 中）。"
type: docs
weight: 200
url: /zh/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


声明用于合并 TrueType 字体的辅助功能。[Font](../../aspose.font/font/) 作为参数传入的 font1 被视为主字体。这意味着许多与最终合并字体相关的特性，如度量、编码结构等，都将从此主字体中获取。

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | 根据传入的字形列表合并字体。为每个传入的字形搜索字符代码，并将找到的字符代码与相应的字形添加到生成的新字体中。 |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | 根据传入的字符代码列表合并字体。要创建所需的生成字体，只需传入希望包含在生成字体中的原始字体的符号代码。与传入代码相关的 [Glyphs](../../aspose.font.glyphs/) 将自动被找到。例如，如果您想在生成字体中包含来自第一种字体的字母 A 和 B 对应的字形，以及来自第二种字体的字母 C 和 D 对应的字形，只需这样调用此方法：**MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**。 |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | 此方法版本旨在您希望显式为生成字体中的字形设置字符代码的情况。并不要求您提供的字形代码必须包含在原始字体中。传入的代码的意义在于它将与生成字体中的相应字形标识符关联。因此，处理字典参数[code, glyph identifier]中每对的规则是，仅从原始字体中获取字形标识符，然后将其与生成字体中的相应代码链接。当第一种字体中的某些代码与第二种字体中的相同代码冲突时，这可能会很有帮助。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
