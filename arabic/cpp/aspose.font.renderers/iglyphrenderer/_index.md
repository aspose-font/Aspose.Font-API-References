---
title: "Aspose::Font::Renderers::IGlyphRenderer class"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Renderers::IGlyphRenderer class. واجهة تُستخدم لرسم glyphs في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


واجهة تُستخدم لتصوير الرموز.

```cpp
class IGlyphRenderer : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | يرسم glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | يرسم glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | يرسم glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | يرسم glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | يرسم glyph، وهو هدف هذا الإصدار المحمل - لاستخدامه مع ذاكرة التخزين المؤقت للـ glyphs. |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | يرسم glyph باستخدام مسار glyph مستقل. عائلة الدوال [RenderGlyph()](./renderglyph/) تغير مسار glyph عند الرسم. يؤدي ذلك إلى ضرورة إعادة تحميل هذا glyph مرة أخرى. تستخدم هذه الدالة نسخة من مسار glyph ولا تغير مسار glyph الأصلي، لذا يمكن إعادة استخدام نفس glyph عدة مرات. يُقصد بهذا الإصدار من الدالة الاستخدام مع ذاكرة التخزين المؤقت للـ glyphs. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
