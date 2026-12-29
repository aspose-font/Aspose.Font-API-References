---
title: "Aspose::Font::Glyphs::IGlyphAccessor Klasse"
linktitle: "IGlyphAccessor"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor Klasse. Definiert die Funktionalität zum Abrufen bestimmter Glyph-Identifikatoren und Glyphen in C++."
type: docs
weight: 1000
url: /de/cpp/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor class


Definiert die Funktionalität zum Abrufen bestimmter Glyph‑Bezeichner und Glyphs.

```cpp
class IGlyphAccessor : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | [Glyph](../glyph/) ID-Typenspezifikation. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Gibt alle Glyph-IDs zurück, die im [Font](../../aspose.font/font/) verfügbar sind. Die [Glyph](../glyph/) ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyph-Name, eine Instanz der Klasse ([GlyphStringId](../glyphstringid/)). Die ID von TTF ist ein int-Index, eine Instanz der Klasse ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<GlyphId\>\&) | Gibt das Glyph anhand der Glyph-ID zurück. Die [Glyph](../glyph/)‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. [GlyphId](../glyphid/) – abgeleitetes Objekt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyph-Name, eine Instanz der Klasse ([GlyphStringId](../glyphstringid/)). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) | Erhalte die Glyph‑Darstellung für Text. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
