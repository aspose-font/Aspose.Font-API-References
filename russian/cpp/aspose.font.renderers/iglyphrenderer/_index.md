---
title: "Aspose::Font::Renderers::IGlyphRenderer class"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Renderers::IGlyphRenderer class. Интерфейс, используемый для рендеринга глифов в C++."
type: docs
weight: 300
url: /ru/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


Интерфейс, используемый для отрисовки глифов.

```cpp
class IGlyphRenderer : public virtual System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | Отрисовывает глиф. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | Отрисовывает глиф. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Отрисовывает глиф. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Отрисовывает глиф. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Отрисовывает глиф, цель этой перегруженной версии — использовать кэш для глифов. |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Отрисовывает глиф, используя независимый путь глифа. Семейство функций [RenderGlyph()](./renderglyph/) изменяет путь глифа при рендеринге. Это приводит к необходимости повторно загружать этот глиф. Эта функция использует копию пути глифа и не изменяет оригинальный путь глифа, поэтому один и тот же глиф может быть использован многократно. Эта версия функции предназначена для использования с кэшем глифов. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
