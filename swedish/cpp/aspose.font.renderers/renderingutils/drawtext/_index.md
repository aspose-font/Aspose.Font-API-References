---
title: "Aspose::Font::Renderers::RenderingUtils::DrawText metod"
linktitle: "DrawText"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::RenderingUtils::DrawText metod. Renderar text i BitMap. Returnerar resultatet i PNG-format som en byte-ström i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.renderers/renderingutils/drawtext/
---
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Text representerad som en array av glyfid. |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |

### ReturnValue

Bild i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double, RenderingUtils::LineSpacingType, int32_t, int32_t) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize, RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Text representerad som en array av glyfid. |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |
| lineSpacingType | RenderingUtils::LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckensnittshöjd |
| lineSpacingValue | int32_t | Värde för radavstånd |
| maxWidth | int32_t | Maximal bredd i pixlar för bilden |

### ReturnValue

Bild i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::String\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::String &text, double fontSize)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| text | const System::String\& | Text |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |

### ReturnValue

Bild i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::String\&, double, RenderingUtils::LineSpacingType, int32_t, int32_t) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::String &text, double fontSize, RenderingUtils::LineSpacingType lineSpacingType, int32_t lineSpacingValue, int32_t maxWidth)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| text | const System::String\& | Text |
| fontSize | double | [Font](../../../aspose.font/font/) storlek |
| lineSpacingType | RenderingUtils::LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckensnittshöjd |
| lineSpacingValue | int32_t | Värde för radavstånd |
| maxWidth | int32_t | Maximal bredd i pixlar för bilden |

### ReturnValue

Bild i PNG-format som en byte-ström

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
