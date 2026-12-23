---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts 方法"
linktitle: "MergeFonts"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts 方法。根据传入的字形列表合并字体。为每个传入的字形搜索字符代码，并将找到的字符代码与相应的字形添加到结果新字体中，使用 C++。"
type: docs
weight: 100
url: /zh/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


根据传入的字形列表合并字体。为每个传入的字形搜索字符代码，并将找到的字符代码与相应的字形添加到生成的新字体中。

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font1Glyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font2Glyphs, const System::String &newFontName)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font1Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | 第一个字体的字形列表 |
| font2Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | 第二个字体的字形列表 |
| newFontName | const System::String\& | 结果字体的期望名称 |

### ReturnValue

合并后的字体

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


根据传入的字符代码列表合并字体。要创建期望的结果字体，只需传入您希望包含到结果字体中的原始字体的符号代码。与传入代码相关的 [Glyphs](../../../aspose.font.glyphs/) 将自动找到。例如，如果您想在结果字体中包含来自第一字体的字母 A 和 B 对应的字形，以及来自第二字体的字母 C 和 D 对应的字形，只需这样调用此方法：**MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**。

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &font1CharCodes, const System::ArrayPtr<uint32_t> &font2CharCodes, const System::String &newFontName)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font1CharCodes | const System::ArrayPtr\<uint32_t\>\& | 从第一个字体中获取的代码 |
| font2CharCodes | const System::ArrayPtr\<uint32_t\>\& | 从第二个字体中获取的代码 |
| newFontName | const System::String\& | 结果字体的期望名称 |

### ReturnValue

合并后的字体

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


此方法版本旨在您希望显式为生成字体中的字形设置字符代码的情况。并不要求您提供的字形代码必须包含在原始字体中。传入的代码的意义在于它将与生成字体中的相应字形标识符关联。因此，处理字典参数[code, glyph identifier]中每对的规则是，仅从原始字体中获取字形标识符，然后将其与生成字体中的相应代码链接。当第一种字体中的某些代码与第二种字体中的相同代码冲突时，这可能会很有帮助。

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font1Dict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font2Dict, const System::String &newFontName)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| font1Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | 来自第一个字体的包含 [symbol code, glyph identifier] 对的字典 |
| font2Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | 来自第二个字体的包含 [symbol code, glyph identifier] 对的字典 |
| newFontName | const System::String\& | 结果字体的期望名称 |

### ReturnValue

合并后的字体

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
