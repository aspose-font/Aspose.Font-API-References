---
title: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph method. Renderar glyph i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Renderar glyf.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Den [Font](../../../aspose.font/font/) som innehåller glyphen. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | const System::SharedPtr\<IFont\>\& | Fonten som innehåller glyphen. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |
| glyph | const System::SharedPtr\<Glyphs::Glyph\>\& | Glyph att rendera. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matris som tillämpas på glyfkoordinater. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderar glyf.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Den [Font](../../../aspose.font/font/) som innehåller glyphen. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matris som tillämpas på glyfkoordinater. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


Renderar glyf.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Den [Font](../../../aspose.font/font/) som innehåller glyphen. |
| glyphIndex | uint32_t | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


Renderar glyf.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | Den [Font](../../../aspose.font/font/) som innehåller glyphen. |
| glyphIndex | uint32_t | Fysisk glyph-index inuti [Font](../../../aspose.font/font/). Observera att detta inte är en unicode. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | Matris som tillämpas på glyfkoordinater. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
