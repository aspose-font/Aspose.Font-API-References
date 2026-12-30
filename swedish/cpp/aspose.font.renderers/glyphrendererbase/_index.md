---
title: "Aspose::Font::Renderers::GlyphRendererBase-klass"
linktitle: "GlyphRendererBase"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Renderers::GlyphRendererBase-klass. Representerar basklass för glyf‑renderare i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class


Representerar basklass för glyfrenderare.

```cpp
class GlyphRendererBase : public Aspose::Font::Renderers::IGlyphRenderer
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t) override | Renderar glyf. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, uint32_t, const System::SharedPtr\<TransformationMatrix\>\&) override | Renderar glyf. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Renderar glyf. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Renderar glyf. |
| [RenderGlyph](./renderglyph/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer. |
| [RenderIndependentGlyphPath](./renderindependentglyphpath/)(const System::SharedPtr\<IFont\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::Glyph\>\&, const System::SharedPtr\<TransformationMatrix\>\&) override | Ritar tecken med en oberoende teckenväg. [RenderGlyph()](./renderglyph/) funktionsfamiljen ändrar teckenvägen vid rendering. Detta leder till att tecknet måste laddas om igen. Denna funktion använder en kopia av teckenvägen och ändrar inte den ursprungliga teckenvägen, så samma tecken kan återanvändas flera gånger. Denna version av funktionen är avsedd för användning med en cache av tecken. |
## Se även

* Class [IGlyphRenderer](../iglyphrenderer/)
* Namespace [Aspose::Font::Renderers](../)
* Library [Aspose.Font for C++](../../)
