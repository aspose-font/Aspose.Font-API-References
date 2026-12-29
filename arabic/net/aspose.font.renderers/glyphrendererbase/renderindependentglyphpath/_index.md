---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة GlyphRendererBase. تقوم بعرض الرمز باستخدام مسار رمز مستقل. عائلة الدالة RenderGlyph تغير مسار الرمز عند العرض. يؤدي ذلك إلى ضرورة إعادة تحميل هذا الرمز مرة أخرى. تستخدم هذه الدالة نسخة من مسار الرمز ولا تغير مسار الرمز الأصلي بحيث يمكن إعادة استخدام نفس الرمز عدة مرات. تم تصميم هذه النسخة من الدالة للاستخدام مع ذاكرة تخزين مؤقت للرموز"
type: docs
weight: 20
url: /ar/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

يعرض glyph باستخدام مسار glyph مستقل. عائلة الدوال RenderGlyph() تغير مسار glyph أثناء العرض. وهذا يؤدي إلى ضرورة إعادة تحميل هذا glyph مرة أخرى. تستخدم هذه الدالة نسخة من مسار glyph ولا تغير مسار glyph الأصلي، لذا يمكن إعادة استخدام نفس glyph عدة مرات. يُقصد بهذا الإصدار من الدالة الاستخدام مع ذاكرة التخزين المؤقت للـ glyphs.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الخط | IFont | الخط الذي يحتوي على الرمز. |
| glyphId | GlyphId | فهرس الحرف الفيزيائي داخل الخط. لاحظ أن هذا ليس يونيكود. |
| رمز | شكل | الرمز للعرض. |
| glyphPlacementMatrix | TransformationMatrix | المصفوفة التي تُطبق على إحداثيات الحرف. |

### انظر أيضًا

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


