---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method"
linktitle: "RenderGlyph"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph method. يرسم الحرف في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.renderers/iglyphrenderer/renderglyph/
---
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


يرسم glyph.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |
| حرف | const System::SharedPtr\<Glyphs::Glyph\>\& | الحرف المراد رسمه. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


يرسم glyph.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphIndex | uint32_t | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## IGlyphRenderer::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphIndex | uint32_t | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [IGlyphRenderer](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
