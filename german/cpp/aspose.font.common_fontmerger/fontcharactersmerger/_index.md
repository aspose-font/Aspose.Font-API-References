---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger Klasse"
linktitle: "FontCharactersMerger"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger Klasse. Deklariert die Funktionalität zum Zusammenführen von Schriftarten unterschiedlicher Typen. Ein Schriftartenpaar wird für den Zusammenführungs‑Vorgang benötigt. Eine Schriftart aus diesem Paar wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften, die die endgültige zusammengeführte Schriftart betreffen, wie Metriken, Kodierungsstruktur und andere, von dieser primären Schriftart übernommen werden. Die andere Schriftart aus diesem Paar (sekundär) liefert nur Glyphen für die endgültige zusammengeführte Schriftart in C++."
type: docs
weight: 100
url: /de/cpp/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class


Deklariert die Funktionalität zum Zusammenführen von Schriftarten unterschiedlicher Typen. Für den Merge‑Vorgang wird ein Schriftarten‑Paar benötigt. Eine Schriftart dieses Paares wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften der endgültig zusammengeführten Schrift, wie Metriken, Kodierungsstruktur und andere, von dieser primären Schriftart übernommen werden. Die andere Schriftart dieses Paares (sekundär) liefert nur Glyphen für die endgültig zusammengeführte Schrift.

```cpp
class FontCharactersMerger : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [get_PrimaryFont](./get_primaryfont/)() | Gibt die primäre Schriftart zurück. |
| virtual [get_SecondaryFont](./get_secondaryfont/)() | Erhält sekundäre Schriftart. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Führt Schriftarten basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schriftart ein. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Führt Schriftarten basierend auf übergebenen Zeichencode-Listen zusammen. Um die gewünschte resultierende Schriftart zu erstellen, übergeben Sie einfach Symbolcodes aus den Originalschriftarten, die Sie in die resultierende Schriftart aufnehmen möchten. [Glyphs](../../aspose.font.glyphs/) die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen, die zu den Buchstaben A und B aus der ersten Schriftart und Glyphen, die zu den Buchstaben C und D aus der zweiten Schriftart gehören, in die resultierende Schriftart aufnehmen möchten, rufen Sie diese Methode wie folgt auf: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schriftart explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschriftart enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifier in der resultierenden Schriftart verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den Dictionary‑Parameter [code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifier aus der Originalschriftart genommen und anschließend mit dem entsprechenden Code in der resultierenden Schriftart verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schriftart mit denselben Codes der zweiten Schriftart kollidieren. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Common_FontMerger](../)
* Library [Aspose.Font for C++](../../)
