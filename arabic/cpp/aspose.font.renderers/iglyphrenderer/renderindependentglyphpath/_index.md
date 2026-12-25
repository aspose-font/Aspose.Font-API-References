---
title: "Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath method"
linktitle: "RenderIndependentGlyphPath"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath method. يرسم الحرف باستخدام مسار حرف مستقل. عائلة الدالة RenderGlyph() تغير مسار الحرف عند العرض. يؤدي ذلك إلى ضرورة إعادة تحميل هذا الحرف مرة أخرى. تستخدم هذه الدالة نسخة من مسار الحرف ولا تغير مسار الحرف الأصلي، لذا يمكن إعادة استخدام نفس الحرف عدة مرات. تم تصميم هذا الإصدار من الدالة للاستخدام مع ذاكرة تخزين مؤقت للحروف في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/
---
## IGlyphRenderer::RenderIndependentGlyphPath method


يرسم الحرف باستخدام مسار حرف مستقل. عائلة الدوال [RenderGlyph()](../renderglyph/) تغير مسار الحرف عند الرسم. وهذا يؤدي إلى ضرورة إعادة تحميل هذا الحرف مرة أخرى. تستخدم هذه الدالة نسخة من مسار الحرف ولا تغيّر مسار الحرف الأصلي، لذا يمكن إعادة استخدام نفس الحرف عدة مرات. تم تصميم هذا الإصدار من الدالة للاستخدام مع ذاكرة تخزين مؤقت للحروف.

```cpp
virtual void Aspose::Font::Renderers::IGlyphRenderer::RenderIndependentGlyphPath(const System::SharedPtr<IFont> &font, const System::SharedPtr<Glyphs::GlyphId> &glyphId, const System::SharedPtr<Glyphs::Glyph> &glyph, const System::SharedPtr<TransformationMatrix> &glyphPlacementMatrix)=0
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
