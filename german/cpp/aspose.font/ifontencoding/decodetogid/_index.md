---
title: "Aspose::Font::IFontEncoding::DecodeToGid‑Methode"
linktitle: "DecodeToGid"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontEncoding::DecodeToGid‑Methode. Dekodiert einen Zeichencode und gibt die Glyph‑ID zurück. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph‑Name, eine Instanz der Klasse (GlyphStringId). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse (GlyphUInt32Id). Hinweis: Der Zeichencode muss nicht unbedingt ein Unicode sein. Der Zeichencode ist ein Zeichen‑Index in der Font‑Codierung „Tabelle“ in C++."
type: docs
weight: 100
url: /de/cpp/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding::DecodeToGid method


Dekodiert einen Zeichencode und gibt die Glyph‑ID zurück. Die Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von [Type1](../../../aspose.font.type1/) ist ein Glyph‑Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). Hinweis: Der Zeichencode muss nicht unbedingt ein Unicode sein. Der Zeichencode ist ein Zeichen‑Index in der [Font](../../font/) Codierung „Tabelle“.

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGid(uint32_t charCode)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charCode | uint32_t | Zeichencode, um den Glyph-Bezeichner zu erhalten. |

### ReturnValue

Glyph‑Bezeichner bezogen auf übergebenen charCode.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
