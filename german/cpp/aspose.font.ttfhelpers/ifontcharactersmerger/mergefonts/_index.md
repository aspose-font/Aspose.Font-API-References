---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts Methode"
linktitle: "MergeFonts"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts Methode. Fügt Schriften basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schrift in C++ ein."
type: docs
weight: 100
url: /de/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


Führt Schriften basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe einen Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schrift ein.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font1Glyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font2Glyphs, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Liste der Glyphen der ersten Schrift |
| font2Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Liste der Glyphen aus zweiter Schriftart |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


Fügt Schriftarten basierend auf den übergebenen Listen von Zeichencodes zusammen. Um die gewünschte resultierende Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes aus den Originalschriftarten, die Sie in die resultierende Schriftart aufnehmen möchten. [Glyphs](../../../aspose.font.glyphs/) die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen, die den Buchstaben A und B aus der ersten Schriftart sowie Glyphen, die den Buchstaben C und D aus der zweiten Schriftart entsprechen, in die resultierende Schriftart aufnehmen möchten, rufen Sie diese Methode wie folgt auf: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &font1CharCodes, const System::ArrayPtr<uint32_t> &font2CharCodes, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1CharCodes | const System::ArrayPtr\<uint32_t\>\& | Codes zum Übernehmen aus erster Schriftart |
| font2CharCodes | const System::ArrayPtr\<uint32_t\>\& | Codes zum Übernehmen aus zweiter Schriftart |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schriftart explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschriftart enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifier in der resultierenden Schriftart verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den Dictionary‑Parameter [code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifier aus der Originalschriftart genommen und anschließend mit dem entsprechenden Code in der resultierenden Schriftart verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schriftart mit denselben Codes der zweiten Schriftart kollidieren.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font1Dict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font2Dict, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Wörterbuch mit Paaren [symbol code, glyph identifier] aus erster Schriftart |
| font2Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Wörterbuch mit Paaren [symbol code, glyph identifier] aus zweiter Schriftart |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
