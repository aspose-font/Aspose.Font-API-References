---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph method. C++'ta glifi render eder."
type: docs
weight: 100
url: /tr/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Glifi işler.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Glifi içeren [Font](../../../aspose.font/font/). |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Glifi işler, bu aşırı yüklenmiş sürümün amacı - glif önbelleğiyle kullanılmak üzere.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yazı tipi | const System::SharedPtr\<IFont\>\& | Glifi içeren yazı tipi. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Render edilecek glif. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Glif koordinatlarına uygulanan matris. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Glifi işler.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Glifi içeren [Font](../../../aspose.font/font/). |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Glif koordinatlarına uygulanan matris. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Glifi işler.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Glifi içeren [Font](../../../aspose.font/font/). |
| glyphIndex | uint32_t | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Glifi işler.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Glifi içeren [Font](../../../aspose.font/font/). |
| glyphIndex | uint32_t | [Font](../../../aspose.font/font/) içinde fiziksel glif indeksi. Bunun bir unicode olmadığını unutmayın. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Glif koordinatlarına uygulanan matris. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
