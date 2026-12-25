---
title: "Aspose::Font::IFontEncoding::UnicodeToGid‑Methode"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontEncoding::UnicodeToGid‑Methode. Dekodiert ein Unicode und gibt die Glyph‑ID zurück. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph‑Name, eine Instanz der Klasse (GlyphStringId). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse (GlyphUInt32Id) in C++."
type: docs
weight: 500
url: /de/cpp/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding::UnicodeToGid method


Dekodiert ein Unicode und gibt die Glyph‑ID zurück. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von [Type1](../../../aspose.font.type1/) ist ein Glyph‑Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../)).

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::UnicodeToGid(uint32_t unicode)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| unicode | uint32_t | Unicode, um den Glyph-Bezeichner zu erhalten. |

### ReturnValue

Glyph-Bezeichner, der zum übergebenen Unicode gehört.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
