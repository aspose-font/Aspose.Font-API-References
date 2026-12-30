---
title: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById-Methode"
linktitle: "GetGlyphById"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById-Methode. Gibt ein Glyph anhand der Glyph-ID zurück. Eine Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der Klasse (GlyphStringId). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse (GlyphUInt32Id) in C++."
type: docs
weight: 300
url: /de/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


Gibt ein Glyph anhand der Glyph-ID zurück. [Glyph](../../glyph/)‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. [GlyphId](../../glyphid/) – abgeleitetes Objekt. Zum Beispiel: Die ID von [Type1](../../../aspose.font.type1/) ist ein Glyph-Name, eine Instanz der Klasse ([GlyphStringId](../../glyphstringid/)). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../../glyphuint32id/)).

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| ID | const System::SharedPtr\<GlyphId\>\& | Glyph-ID. |

### ReturnValue

[Glyph](../../glyph/)

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
