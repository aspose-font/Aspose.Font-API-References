---
title: "Klasse FontCharactersMerger"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Common_FontMerger.FontCharactersMerger‑Klasse. Deklariert die Funktionalität zum Zusammenführen von Schriften unterschiedlicher Typen. Ein Schriftenpaar wird für den Merge‑Vorgang benötigt. Eine Schrift aus diesem Paar wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften der endgültig zusammengeführten Schrift, wie z. B. die Metrik‑Kodierungsstruktur und weitere, von dieser primären Schrift übernommen werden. Die zweite Schrift aus diesem Paar liefert sekundär nur Glyphen für die endgültig zusammengeführte Schrift."
type: docs
weight: 150
url: /de/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Deklariert Funktionalität zum Zusammenführen von Fonts unterschiedlicher Typen. Ein Font-Paar wird für den Merge-Vorgang benötigt. Ein Font aus diesem Paar wird als primär betrachtet. Das bedeutet, dass viele Eigenschaften des endgültigen zusammengeführten Fonts, wie Metriken, Kodierungsstruktur und weitere, von diesem primären Font übernommen werden. Der andere Font aus dem Paar (sekundär) liefert nur Glyphen für den endgültigen zusammengeführten Font.

```csharp
public abstract class FontCharactersMerger
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Liefert die primäre Schrift. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | Liefert die sekundäre Schrift. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Führt Schriften basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schrift ein. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schrift explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschrift enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifikator in der resultierenden Schrift verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den dictionary parameter[code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifikator aus der Originalschrift genommen und anschließend mit dem entsprechenden Code in der resultierenden Schrift verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schrift mit denselben Codes der zweiten Schrift kollidieren. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Führt Schriftarten basierend auf übergebenen Listen von Zeichenkodierungen zusammen. Um die gewünschte Ergebnis‑Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes der Originalschriftarten, die Sie in die Ergebnis‑Schriftart aufnehmen möchten. Glyphen, die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen für die Buchstaben A und B aus der ersten Schriftart und Glyphen für die Buchstaben C und D aus der zweiten Schriftart in die Ergebnis‑Schriftart aufnehmen möchten, rufen Sie diese Methode einfach wie folgt auf: |

### Siehe auch

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


