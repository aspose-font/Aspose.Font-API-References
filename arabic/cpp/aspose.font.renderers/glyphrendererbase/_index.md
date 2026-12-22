---
title: "Aspose::Font::Renderers::GlyphRendererBase class"
linktitle: "GlyphRendererBase"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Renderers::GlyphRendererBase class. يمثل الفئة الأساسية لمُعالجات glyph في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class


يمثل الفئة الأساسية لمُعالجة الرموز.

```cpp
class GlyphRendererBase : public Aspose::Font::Renderers::IGlyphRenderer
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) override | يرسم glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) override | يرسم glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرسم glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | يرسم glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | يرسم glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs. |
| [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | يرسم glyph باستخدام مسار glyph مستقل. عائلة الدوال [RenderGlyph()](./renderglyph/) تغير مسار glyph عند الرسم. يؤدي ذلك إلى ضرورة إعادة تحميل هذا glyph مرة أخرى. تستخدم هذه الدالة نسخة من مسار glyph ولا تغير مسار glyph الأصلي، لذا يمكن إعادة استخدام نفس glyph عدة مرات. يُقصد بهذا الإصدار من الدالة الاستخدام مع ذاكرة التخزين المؤقت للـ glyphs. |
## انظر أيضًا

* Class [IGlyphRenderer](../iglyphrenderer/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
