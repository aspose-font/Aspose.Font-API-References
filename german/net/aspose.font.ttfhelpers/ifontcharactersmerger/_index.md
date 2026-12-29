---
title: "Schnittstelle IFontCharactersMerger"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfHelpers.IFontCharactersMerger Schnittstelle. Deklariert Hilfsfunktionen zum Zusammenführen von TrueType-Fonts. Der als Parameter übergebene Font font1 wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften des endgültig zusammengeführten Fonts, wie Metrik-Kodierungsstruktur und weitere, von diesem primären Font übernommen werden."
type: docs
weight: 1030
url: /de/net/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger interface

Deklariert Hilfsfunktionen zum Zusammenführen von TrueType-Fonts. Der als Parameter übergebene Font font1 wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften, die den endgültig zusammengeführten Font betreffen, wie Metriken, Codierungsstruktur und andere, von diesem primären Font übernommen werden.

```csharp
public interface IFontCharactersMerger
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Führt Fonts basierend auf übergebenen Glyph-Listen zusammen. Sucht für jedes übergebene Glyph nach einem Zeichencode und fügt den gefundenen Zeichencode mit dem entsprechenden Glyph in den resultierenden neuen Font ein. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schrift explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschrift enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifikator in der resultierenden Schrift verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den dictionary parameter[code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifikator aus der Originalschrift genommen und anschließend mit dem entsprechenden Code in der resultierenden Schrift verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schrift mit denselben Codes der zweiten Schrift kollidieren. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Führt Schriftarten basierend auf übergebenen Listen von Zeichenkodierungen zusammen. Um die gewünschte Ergebnis‑Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes der Originalschriftarten, die Sie in die Ergebnis‑Schriftart aufnehmen möchten. Glyphen, die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen für die Buchstaben A und B aus der ersten Schriftart und Glyphen für die Buchstaben C und D aus der zweiten Schriftart in die Ergebnis‑Schriftart aufnehmen möchten, rufen Sie diese Methode einfach wie folgt auf: |

### Siehe auch

* namespace [Aspose.Font.TtfHelpers](../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../)


