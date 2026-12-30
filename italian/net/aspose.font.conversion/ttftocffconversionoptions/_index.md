---
title: "Classe TtfToCffConversionOptions"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Conversion.TtfToCffConversionOptions. Rappresenta le opzioni per convertire un font TrueType in formato CFF"
type: docs
weight: 180
url: /it/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Rappresenta le opzioni per convertire un font TrueType in formato CFF.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Specifica il nome del font CFF creato durante la conversione di un font TrueType in CFF. Se vuoto, viene utilizzato il nome del font TrueType originale. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Specifica se generare un font CFF con chiave CID durante la conversione di un font TrueType in CFF. Se `true`, viene generato un font CFF con chiave CID, consentendo di preservare fino a 65.535 glifi del font TrueType originale, ma senza informazioni di codifica. Se `false`, viene generato un font CFF normale, consentendo di preservare le informazioni di codifica, ma limitando il numero di glifi codificati a 255. Il valore predefinito è true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Specifica il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) è impostato su `true`. Il valore predefinito è \"Identity\". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Specifica il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) è impostato su `true`. Il valore predefinito è \"Adobe\". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Specifica il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) è impostato su `true`. Il valore predefinito è 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione di un font da TTF a formato CFF. L'opzione SearchForDuplicates è usata per impostazione predefinita. |

### Vedi anche

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


