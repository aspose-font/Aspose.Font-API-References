---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger Klasse"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger Klasse. Deklariert Hilfsfunktionen zum Zusammenführen von TrueType-Schriften. Die Schrift, die über den Parameter font1 übergeben wird, gilt als primär. Das bedeutet, dass viele Eigenschaften der endgültig zusammengeführten Schrift, wie Metriken, Kodierungsstruktur und weitere, aus dieser primären Schrift in C++ übernommen werden."
type: docs
weight: 200
url: /de/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


Deklariert Hilfsfunktionen zum Zusammenführen von TrueType-Schriften. Die [Font](../../aspose.font/font/), die über den Parameter font1 übergeben wird, gilt als primär. Das bedeutet, dass viele Eigenschaften der endgültig zusammengeführten Schrift, wie Metriken, Kodierungsstruktur und weitere, aus dieser primären Schrift übernommen werden.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Führt Schriften basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe einen Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schrift ein. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Führt Schriftarten basierend auf übergebenen Zeichencode-Listen zusammen. Um die gewünschte resultierende Schriftart zu erstellen, übergeben Sie einfach Symbolcodes aus den Originalschriftarten, die Sie in die resultierende Schriftart aufnehmen möchten. [Glyphs](../../aspose.font.glyphs/) die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen, die zu den Buchstaben A und B aus der ersten Schriftart und Glyphen, die zu den Buchstaben C und D aus der zweiten Schriftart gehören, in die resultierende Schriftart aufnehmen möchten, rufen Sie diese Methode wie folgt auf: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schriftart explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschriftart enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifier in der resultierenden Schriftart verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den Dictionary‑Parameter [code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifier aus der Originalschriftart genommen und anschließend mit dem entsprechenden Code in der resultierenden Schriftart verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schriftart mit denselben Codes der zweiten Schriftart kollidieren. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
