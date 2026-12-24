---
title: "Aspose::Font::Glyphs::GlyphId Klasse"
linktitle: "GlyphId"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Glyphs::GlyphId Klasse. Stellt Glyphen-IDs dar, die im Font verfügbar sind. Eine Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Fonttyp abhängt. Zum Beispiel: Die ID von Type1'' ist ein Glyphenname, eine Instanz der (GlyphStringId) Klasse. Die ID von TTF'' ist ein int-Index, eine Instanz der (GlyphUInt32Id) Klasse in C++."
type: docs
weight: 500
url: /de/cpp/aspose.font.glyphs/glyphid/
---
## GlyphId class


Stellt Glyphen-IDs dar, die im [Font](../../aspose.font/font/) verfügbar sind. Die [Glyph](../glyph/)-ID ist eine eindeutige Nummer für eine Glyphe, die vom Fonttyp abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/)'s ist ein Glyphenname, eine Instanz der ([GlyphStringId](../glyphstringid/)) Klasse. Die ID von TTF ist ein int-Index, eine Instanz der ([GlyphUInt32Id](../glyphuint32id/)) Klasse.

```cpp
class GlyphId : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [CompareTo](./compareto/)(System::SharedPtr\<GlyphId\>) |  |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | Gibt true zurück, wenn zwei Glyph-IDs nicht gleich sind. |
| virtual [GetHashCode](./gethashcode/)() const | Gibt den Hashcode des Objekts zurück. |
| virtual [ToGlyphStringId](./toglyphstringid/)() | Virtuelle Umwandlung zu [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) überschreibt, um eine Instanz zurückzugeben. |
| virtual [ToGlyphUInt32Id](./toglyphuint32id/)() | Virtuelle Umwandlung zu [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) überschreibt, um eine Instanz zurückzugeben. |
| virtual [ToString](./tostring/)() const | Gibt die Zeichenkettenrepräsentation der Glyph-ID zurück. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
