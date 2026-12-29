---
title: "Aspose::Font::IFontEncoding class"
linktitle: "IFontEncoding"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontEncoding class. Definiert eine Schnittstelle für die Schriftkodierung in C++."
type: docs
weight: 1400
url: /de/cpp/aspose.font/ifontencoding/
---
## IFontEncoding class


Definiert eine Schnittstelle für die [Font](../font/)-Kodierung.

```cpp
class IFontEncoding : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [DecodeToGid](./decodetogid/)(uint32_t) | Dekodiert einen Zeichencode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyphenname, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). Hinweis: Der Zeichencode ist nicht zwingend Unicode. Der Zeichencode ist ein Zeichenindex in der [Font](../font/)-Kodierungstabelle "Tabelle". |
| virtual [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) | Parametrisierte Dekodiermethode. |
| virtual [Encode](./encode/)(uint32_t, uint32_t) | Kodiert die Glyphe. Für TTF-Schriften ist der charCode Unicode. |
| virtual [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Dekodiert Gid zu Unicode. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyphenname, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
| virtual [UnicodeToGid](./unicodetogid/)(uint32_t) | Dekodiert ein Unicode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyphenname, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
