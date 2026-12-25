---
title: "Aspose::Font::Renderers::GlyphRendererBase class"
linktitle: "GlyphRendererBase"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Renderers::GlyphRendererBase class. Stellt die Basisklasse für Glyph-Renderer in C++ dar."
type: docs
weight: 200
url: /de/cpp/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class


Stellt die Basisklasse für Glyphen-Renderer dar.

```cpp
class GlyphRendererBase : public Aspose::Font::Renderers::IGlyphRenderer
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) override | Rendert Glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) override | Rendert Glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Rendert Glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Rendert Glyph. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Rendert Glyph, ein Ziel dieser überladenen Version – zur Verwendung mit einem Cache für Glyphs. |
| [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Rendert Glyph mit einem unabhängigen Glyph-Pfad. Die Funktionsfamilie [RenderGlyph()](./renderglyph/) ändert den Glyph-Pfad beim Rendern. Das führt dann zur Notwendigkeit, dieses Glyph erneut zu laden. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den ursprünglichen Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach wiederverwendet werden kann. Diese Version der Funktion ist für die Verwendung mit einem Glyph-Cache vorgesehen. |
## Siehe auch

* Class [IGlyphRenderer](../iglyphrenderer/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
