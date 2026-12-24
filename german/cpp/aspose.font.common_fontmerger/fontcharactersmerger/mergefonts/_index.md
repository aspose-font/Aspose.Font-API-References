---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts Methode"
linktitle: "MergeFonts"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts Methode. Fügt Schriftarten basierend auf den übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schriftart in C++ ein."
type: docs
weight: 300
url: /de/cpp/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


Führt Schriftarten basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schriftart ein.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &primaryFontGlyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &secondaryFontGlyphs, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Liste von Glyphen, die aus der primären Schriftart übernommen werden sollen |
| secondaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Liste von Glyphen, die aus der sekundären Schriftart übernommen werden sollen |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


Fügt Schriftarten basierend auf den übergebenen Listen von Zeichencodes zusammen. Um die gewünschte resultierende Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes aus den Originalschriftarten, die Sie in die resultierende Schriftart aufnehmen möchten. [Glyphs](../../../aspose.font.glyphs/) die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen, die den Buchstaben A und B aus der ersten Schriftart sowie Glyphen, die den Buchstaben C und D aus der zweiten Schriftart entsprechen, in die resultierende Schriftart aufnehmen möchten, rufen Sie diese Methode wie folgt auf: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &primaryFontCharCodes, const System::ArrayPtr<uint32_t> &secondaryFontCharCodes, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | Codes, die aus der primären Schriftart übernommen werden sollen |
| secondaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | Codes, die aus der sekundären Schriftart übernommen werden sollen |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schriftart explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschriftart enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifier in der resultierenden Schriftart verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den Dictionary‑Parameter [code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifier aus der Originalschriftart genommen und anschließend mit dem entsprechenden Code in der resultierenden Schriftart verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schriftart mit denselben Codes der zweiten Schriftart kollidieren.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &primaryFontDict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &secondaryFontDict, const System::String &newFontName)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Wörterbuch mit Paaren [Symbolcode, Glyphen‑Identifikator] aus der Primärschriftart |
| secondaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Wörterbuch mit Paaren [Symbolcode, Glyphen‑Identifikator] aus der Sekundärschriftart |
| newFontName | const System::String\& | Gewünschter Name für die resultierende Schriftart |

### ReturnValue

Zusammengeführte Schriftart

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
