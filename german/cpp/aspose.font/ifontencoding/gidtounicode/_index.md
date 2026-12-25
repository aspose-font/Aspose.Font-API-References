---
title: "Aspose::Font::IFontEncoding::GidToUnicode-Methode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontEncoding::GidToUnicode-Methode. Dekodiert Gid zu Unicode. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1'' ist ein Glyph-Name, eine Instanz der Klasse (GlyphStringId). Die ID von TTF'' ist ein int‑Index, eine Instanz der Klasse (GlyphUInt32Id) in C++."
type: docs
weight: 400
url: /de/cpp/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding::GidToUnicode method


Dekodiert Gid zu Unicode. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: [Type1](../../../aspose.font.type1/)'s ID ist ein Glyph-Name, eine Instanz der ([GlyphStringId](../))‑Klasse. Die ID von TTF ist ein int‑Index, eine Instanz der ([GlyphUInt32Id](../))‑Klasse.

```cpp
virtual uint32_t Aspose::Font::IFontEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph-Bezeichner des zu dekodierenden Symbols. |

### ReturnValue

Unicode-Wert, der zur übergebenen Glyph-ID gehört.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
