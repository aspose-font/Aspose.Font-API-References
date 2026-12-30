---
title: "Klass TtfToCffConversionOptions"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Conversion.TtfToCffConversionOptions-klass. Representerar alternativ för att konvertera ett TrueType‑teckensnitt till CFF‑format."
type: docs
weight: 180
url: /sv/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Representerar alternativ för att konvertera ett TrueType‑teckensnitt till CFF-format.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | Standardkonstruktorn. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Anger namnet på CFF‑teckensnittet som skapas vid konvertering av ett TrueType‑teckensnitt till CFF. Om tomt används namnet på det ursprungliga TrueType‑teckensnittet. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Anger om ett CID‑baserat CFF‑teckensnitt ska genereras vid konvertering av ett TrueType‑teckensnitt till CFF. Om `true` genereras ett CID‑baserat CFF‑teckensnitt, vilket tillåter att upp till 65 535 teckenformer från det ursprungliga TrueType‑teckensnittet bevaras, men utan kodningsinformation. Om `false` genereras ett vanligt CFF‑teckensnitt, vilket möjliggör bevarande av kodningsinformation, men begränsar antalet kodade teckenformer till 255. Standardvärdet är true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Anger Ordering-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för den genererade CID‑indexerade CFF‑fonten. Detta värde används endast när [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) är satt till `true`. Standardvärdet är "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Anger Registry‑komponenten i ROS (Registry, Ordering, Supplement)-operatorn för den genererade CID‑indexerade CFF‑fonten. Detta värde används endast när [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) är satt till `true`. Standardvärdet är "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Anger Supplement‑komponenten i ROS (Registry, Ordering, Supplement)-operatorn för den genererade CID‑indexerade CFF‑fonten. Detta värde används endast när [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) är satt till `true`. Standardvärdet är 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Strategi som används för att uppdatera strängar i CFF String INDEX‑strukturen när en font konverteras från TTF till CFF‑format. Alternativet SearchForDuplicates används som standard. |

### Se även

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


