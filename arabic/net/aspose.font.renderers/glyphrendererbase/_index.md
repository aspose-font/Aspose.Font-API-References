---
title: "الفئة GlyphRendererBase"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Renderers.GlyphRendererBase. تمثل الفئة الأساسية لمُعالجات الرموز"
type: docs
weight: 620
url: /ar/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

يمثل الفئة الأساسية لمُصيري الحروف.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | يعرض glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | يعرض glyph باستخدام مسار glyph مستقل. عائلة الدوال RenderGlyph() تغير مسار glyph أثناء العرض. وهذا يؤدي إلى ضرورة إعادة تحميل هذا glyph مرة أخرى. تستخدم هذه الدالة نسخة من مسار glyph ولا تغير مسار glyph الأصلي، لذا يمكن إعادة استخدام نفس glyph عدة مرات. يُقصد بهذا الإصدار من الدالة الاستخدام مع ذاكرة التخزين المؤقت للـ glyphs. |

### انظر أيضًا

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


