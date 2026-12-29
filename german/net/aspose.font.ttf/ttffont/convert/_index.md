---
title: "TtfFont.Convert"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfFont Methode. Konvertiert die Schriftart in ein anderes Format"
type: docs
weight: 160
url: /de/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Konvertiert die Schriftart in ein anderes Format.

```csharp
public override Font Convert(FontType fontType)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | Schriftformattyp, in den konvertiert werden soll. |

### Rückgabewert

Schrift in neues Format konvertiert.

## Hinweise

Hinweis: TTF- und CFF-Schriftarten werden jetzt nur noch unterstützt.

### Siehe auch

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | Schriftformattyp, in den konvertiert werden soll. |
| Optionen | ConversionOptions | Optionen, die den Konvertierungsprozess steuern. |

### Rückgabewert

Ein Konvertierungsergebnis, das die konvertierte Schrift und zusätzliche konversionsspezifische Informationen enthält, falls verfügbar.

## Hinweise

Hinweis: TTF- und CFF-Schriftarten werden jetzt nur noch unterstützt.

### Siehe auch

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Konvertiert die Schriftart in ein anderes Format mit eingeschränktem Zeichensatz

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | Schriftformattyp, in den konvertiert werden soll. |
| limitingCharacterSet | ICollection`1 | Eine Sammlung von Zeichen-Codes, die bestimmt, welche Glyphen im resultierenden Font enthalten sind. Übergeben Sie null, um die Schrift zu konvertieren, ohne die Glyphenmenge einzuschränken. |

### Rückgabewert

Schrift in neues Format konvertiert.

## Hinweise

Hinweis: TTF- und CFF-Schriftarten werden jetzt nur noch unterstützt.

### Siehe auch

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Konvertiert die Schriftart in ein anderes Format mit eingeschränktem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | Schriftformattyp, in den konvertiert werden soll. |
| limitingCharacterSet | ICollection`1 | Eine Sammlung von Zeichen-Codes, die bestimmt, welche Glyphen im resultierenden Font enthalten sind. Übergeben Sie null, um die Schrift zu konvertieren, ohne die Glyphenmenge einzuschränken. |
| Optionen | ConversionOptions | Optionen, die den Konvertierungsprozess steuern. |

### Rückgabewert

Ein Konvertierungsergebnis, das die konvertierte Schrift und zusätzliche konversionsspezifische Informationen enthält, falls verfügbar

### Siehe auch

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


