---
title: "طريقة Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph"
linktitle: "RenderGlyph"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph. يرسم الحرف في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.renderers/glyphrendererbase/renderglyph/
---
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) method


يرسم glyph.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | الـ[Font](../../../aspose.font/font/) الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل [Font](../../../aspose.font/font/). لاحظ أن هذا ليس يونيكود. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خط | const System::SharedPtr\<IFont\>\& | الخط الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل [Font](../../../aspose.font/font/). لاحظ أن هذا ليس يونيكود. |
| حرف | const System::SharedPtr\<Glyphs::Glyph\>\& | الحرف المراد رسمه. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | الـ[Font](../../../aspose.font/font/) الذي يحتوي على الحرف. |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | فهرس الحرف الفيزيائي داخل [Font](../../../aspose.font/font/). لاحظ أن هذا ليس يونيكود. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t) method


يرسم glyph.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | الـ[Font](../../../aspose.font/font/) الذي يحتوي على الحرف. |
| glyphIndex | uint32_t | فهرس الحرف الفيزيائي داخل [Font](../../../aspose.font/font/). لاحظ أن هذا ليس يونيكود. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
## GlyphRendererBase::RenderGlyph(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) method


يرسم glyph.

```cpp
void Aspose::Font::Renderers::GlyphRendererBase::RenderGlyph(const System::SharedPtr<IFont> &font, uint32_t glyphIndex, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| font | const System::SharedPtr\<IFont\>\& | الـ[Font](../../../aspose.font/font/) الذي يحتوي على الحرف. |
| glyphIndex | uint32_t | فهرس الحرف الفيزيائي داخل [Font](../../../aspose.font/font/). لاحظ أن هذا ليس يونيكود. |
| glyphPlacementMatrix | const System::SharedPtr\<TransformationMatrix\>\& | المصفوفة التي تُطبق على إحداثيات الحرف. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFont](../../../aspose.font/ifont/)
* Class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* Class [GlyphRendererBase](../)
* Namespace [Aspose::Font::Renderers](../../)
* Library [Aspose.Font for C++](../../../)
