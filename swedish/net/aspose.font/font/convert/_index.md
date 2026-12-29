---
title: "Font.Convert"
second_title: "Aspose.Font för .NET API-referens"
description: "Font-metod. Konverterar Font till ett annat format"
type: docs
weight: 160
url: /sv/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Konverterar Font till ett annat format.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | Teckensnittets formattyp att konvertera till. |

### Returvärde

Teckensnitt konverterat till nytt format.

## Anmärkningar

Obs: Endast TTF‑ och CFF‑teckensnittstyper stöds för närvarande.

### Se även

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Konverterar font till ett annat format med de angivna konverteringsalternativen.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | Teckensnittets formattyp att konvertera till. |
| alternativ | ConversionOptions | Alternativ som styr konverteringsprocessen. |

### Returvärde

Ett konverteringsresultat som innehåller det konverterade teckensnittet och ytterligare konverteringsspecifik information, om tillgänglig.

## Anmärkningar

Obs: Endast TTF‑ och CFF‑teckensnittstyper stöds för närvarande.

### Se även

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


