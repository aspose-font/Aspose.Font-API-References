---
title: "الواجهة IGlyphRenderer"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الواجهة Aspose.Font.Renderers.IGlyphRenderer. تُستخدم الواجهة لتصوير glyphs"
type: docs
weight: 630
url: /ar/net/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer interface

واجهة تُستخدم لتصيير الحروف.

```csharp
public interface IGlyphRenderer
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph)(IFont, GlyphId) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_3)(IFont, uint) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | يعرض glyph. |
| [RenderGlyph](../../aspose.font.renderers/iglyphrenderer/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | يعرض glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/iglyphrenderer/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | يعرض glyph باستخدام مسار glyph مستقل. عائلة الدوال RenderGlyph() تغير مسار glyph أثناء العرض. وهذا يؤدي إلى ضرورة إعادة تحميل هذا glyph مرة أخرى. تستخدم هذه الدالة نسخة من مسار glyph ولا تغير مسار glyph الأصلي، لذا يمكن إعادة استخدام نفس glyph عدة مرات. يُقصد بهذا الإصدار من الدالة الاستخدام مع ذاكرة التخزين المؤقت للـ glyphs. |

### انظر أيضًا

* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


