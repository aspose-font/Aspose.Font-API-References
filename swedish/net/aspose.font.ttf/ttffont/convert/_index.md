---
title: "TtfFont.Convert"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfFont-metod. Konverterar teckensnittet till ett annat format"
type: docs
weight: 160
url: /sv/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Konverterar Font till ett annat format.

```csharp
public override Font Convert(FontType fontType)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | Teckensnittets formattyp att konvertera till. |

### Returvärde

Teckensnitt konverterat till nytt format.

## Anmärkningar

Obs: Endast TTF‑ och CFF‑teckensnittstyper stöds för närvarande.

### Se även

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Konverterar font till ett annat format med de angivna konverteringsalternativen.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Konverterar Font till ett annat format med begränsad teckenuppsättning.

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | Teckensnittets formattyp att konvertera till. |
| limitingCharacterSet | ICollection`1 | En samling av teckenkoder som bestämmer vilka glyfer som inkluderas i det resulterande teckensnittet. Skicka null för att konvertera teckensnittet utan att begränsa glyfuppsättningen. |

### Returvärde

Teckensnitt konverterat till nytt format.

## Anmärkningar

Obs: Endast TTF‑ och CFF‑teckensnittstyper stöds för närvarande.

### Se även

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Konverterar font till ett annat format med begränsad teckenuppsättning med de angivna konverteringsalternativen.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | Teckensnittets formattyp att konvertera till. |
| limitingCharacterSet | ICollection`1 | En samling av teckenkoder som bestämmer vilka glyfer som inkluderas i det resulterande teckensnittet. Skicka null för att konvertera teckensnittet utan att begränsa glyfuppsättningen. |
| alternativ | ConversionOptions | Alternativ som styr konverteringsprocessen. |

### Returvärde

Ett konverteringsresultat som innehåller det konverterade teckensnittet och ytterligare konverteringsspecifik information, om tillgänglig

### Se även

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


