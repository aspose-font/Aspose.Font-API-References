---
title: "Aspose::Font::Ttf::TtfEncoding Klasse"
linktitle: "TtfEncoding"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Ttf::TtfEncoding Klasse. Stellt die TTF‑Font‑Kodierung in C++ dar."
type: docs
weight: 400
url: /de/cpp/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class


Stellt die TTF [Font](../../aspose.font/font/) Kodierung dar.

```cpp
class TtfEncoding : public Aspose::Font::IFontEncoding
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | Die DecodeToGlyphId‑Implementierung des TTF [Font](../../aspose.font/font/) findet die Unicode‑Tabelle und gibt die Glyph‑ID für ein Unicode‑Zeichen zurück. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyph‑Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Die parametrische Version ermöglicht die Verwendung einer spezifischen CMap-Tabelle (nicht Unicode). |
| [Encode](./encode/)(uint32_t, uint32_t) override | Kodiert das Glyph. Für TTF-Schriften ist der Zeichencode Unicode. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Dekodiert die Glyph-ID zu Unicode. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Zum Beispiel: [Type1](../../aspose.font.type1/)'s ID ist ein Glyph-Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Dekodiert ein Unicode und gibt die Glyph-ID zurück. |
## Siehe auch

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
