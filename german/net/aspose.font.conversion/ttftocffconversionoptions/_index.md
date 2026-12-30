---
title: "Klasse TtfToCffConversionOptions"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Conversion.TtfToCffConversionOptions Klasse. Stellt Optionen für die Konvertierung einer TrueType-Schrift in das CFF-Format dar"
type: docs
weight: 180
url: /de/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Stellt Optionen für die Konvertierung eines TrueType-Fonts in das CFF-Format dar.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Gibt den Namen der beim Konvertieren einer TrueType-Schrift in CFF erstellten CFF-Schrift an. Wenn leer, wird der Name der ursprünglichen TrueType-Schrift verwendet. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Gibt an, ob beim Konvertieren einer TrueType-Schrift in CFF eine CID‑basierte CFF‑Schrift erzeugt werden soll. Wenn `true`, wird eine CID‑basierte CFF‑Schrift erzeugt, die bis zu 65.535 Glyphen der ursprünglichen TrueType‑Schrift beibehält, jedoch ohne Kodierungsinformationen. Wenn `false`, wird eine reguläre CFF‑Schrift erzeugt, bei der Kodierungsinformationen beibehalten werden, jedoch die Anzahl der kodierten Glyphen auf 255 begrenzt ist. Der Standardwert ist true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Gibt die Ordering‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) auf `true` gesetzt ist. Der Standardwert ist "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Gibt die Registry‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) auf `true` gesetzt ist. Der Standardwert ist "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Gibt die Supplement‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) auf `true` gesetzt ist. Der Standardwert ist 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Strategie, die zum Aktualisieren von Zeichenketten in der CFF‑String‑INDEX‑Struktur beim Konvertieren einer Schrift von TTF nach CFF‑Format verwendet wird. Die Option SearchForDuplicates wird standardmäßig verwendet. |

### Siehe auch

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


