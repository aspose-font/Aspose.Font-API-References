---
title: "Aspose::Font::Renderers::IGlyphRenderer klass"
linktitle: "IGlyphRenderer"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::IGlyphRenderer klass. Gränssnitt som används för att rendera tecken i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.renderers/iglyphrenderer/
---
## IGlyphRenderer class


Gränssnitt som används för att rendera glyfer.

```cpp
class IGlyphRenderer : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) | Renderar glyf. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) | Renderar glyf. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Renderar glyf. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Renderar glyf. |
| virtual [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer. |
| virtual [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) | Ritar tecken med en oberoende teckenväg. [RenderGlyph()](./renderglyph/) funktionsfamiljen ändrar teckenvägen vid rendering. Detta leder till att tecknet måste laddas om igen. Denna funktion använder en kopia av teckenvägen och ändrar inte den ursprungliga teckenvägen, så samma tecken kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med en cache av tecken. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
