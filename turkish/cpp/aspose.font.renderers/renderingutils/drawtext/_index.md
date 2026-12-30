---
title: "Aspose::Font::Renderers::RenderingUtils::DrawText method"
linktitle: "DrawText"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Renderers::RenderingUtils::DrawText method. BitMap içinde metin render eder. Sonucu C++'ta PNG formatında bayt akışı olarak döndürür."
type: docs
weight: 100
url: /tr/cpp/aspose.font.renderers/renderingutils/drawtext/
---
## RenderingUtils::DrawText(const System::SharedPtr\<Font\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, double) method


[Rendering](../../../aspose.font.rendering/) text in BitMap. Return result in PNG-format as stream of bytes.

```cpp
static System::SharedPtr<System::IO::Stream> Aspose::Font::Renderers::RenderingUtils::DrawText(const System::SharedPtr<Font> &font, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &glyphIds, double fontSize)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Metin, glif tanımlayıcılarının dizisi olarak temsil edilir |
| fontSize | double | [Font](../../../aspose.font/font/) boyutu |

### ReturnValue

PNG formatında görüntü, bayt akışı olarak

## Ayrıca Bakınız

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


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| glyphIds | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Metin, glif tanımlayıcılarının dizisi olarak temsil edilir |
| fontSize | double | [Font](../../../aspose.font/font/) boyutu |
| lineSpacingType | RenderingUtils::LineSpacingType | Satır aralığı türü. Piksel sayısı veya yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | int32_t | Satır aralığının değeri |
| maxWidth | int32_t | Görüntü için piksel cinsinden maksimum genişlik |

### ReturnValue

PNG formatında görüntü, bayt akışı olarak

## Ayrıca Bakınız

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


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| text | const System::String\& | Metin |
| fontSize | double | [Font](../../../aspose.font/font/) boyutu |

### ReturnValue

PNG formatında görüntü, bayt akışı olarak

## Ayrıca Bakınız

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


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<Font\>\& | [Font](../../../aspose.font/font/) |
| text | const System::String\& | Metin |
| fontSize | double | [Font](../../../aspose.font/font/) boyutu |
| lineSpacingType | RenderingUtils::LineSpacingType | Satır aralığı türü. Piksel sayısı veya yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | int32_t | Satır aralığının değeri |
| maxWidth | int32_t | Görüntü için piksel cinsinden maksimum genişlik |

### ReturnValue

PNG formatında görüntü, bayt akışı olarak

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [Font](../../../aspose.font/font/)
* Class [String](../../../system/string/)
* Enum [LineSpacingType](../linespacingtype/)
* Class [RenderingUtils](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
