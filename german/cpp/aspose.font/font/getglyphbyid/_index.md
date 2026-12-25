---
title: "Aspose::Font::Font::GetGlyphById Methode"
linktitle: "GetGlyphById"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Font::GetGlyphById Methode. Gibt ein Glyph anhand seiner Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: Type1''s ID ist ein Glyph-Name, Instanz der (GlyphStringId)-Klasse. TTF''s ID ist ein int-Index, Instanz der (GlyphUInt32Id)-Klasse in C++."
type: docs
weight: 1700
url: /de/cpp/aspose.font/font/getglyphbyid/
---
## Font::GetGlyphById method


Gibt ein Glyph anhand seiner Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: [Type1](../../../aspose.font.type1/)'s ID ist ein Glyph-Name, Instanz der ([GlyphStringId](../))-Klasse. TTF's ID ist ein int-Index, Instanz der ([GlyphUInt32Id](../))-Klasse.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Font::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| ID | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph‑ID. |

### ReturnValue

Glyph.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
