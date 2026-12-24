---
title: "Aspose::Font::Renderers::IGlyphRenderer Klasse"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Renderers::IGlyphRenderer Klasse. Schnittstelle, die zum Rendern von Glyphs in C++ verwendet wird."
type: docs
weight: 300
url: /de/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


Schnittstelle zum Rendern von Glyphen.

```cpp
class IGlyphRenderer : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | Rendert Glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | Rendert Glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Rendert Glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Rendert Glyph. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Rendert Glyph, ein Ziel dieser überladenen Version – zur Verwendung mit einem Cache für Glyphs. |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Rendert Glyph mit einem unabhängigen Glyph-Pfad. Die Funktionsfamilie [RenderGlyph()](./renderglyph/) ändert den Glyph-Pfad beim Rendern. Das führt dann zur Notwendigkeit, dieses Glyph erneut zu laden. Diese Funktion verwendet eine Kopie des Glyph-Pfads und ändert den ursprünglichen Glyph-Pfad nicht, sodass dasselbe Glyph mehrfach wiederverwendet werden kann. Diese Version der Funktion ist für die Verwendung mit einem Glyph-Cache vorgesehen. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
