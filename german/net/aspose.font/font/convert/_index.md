---
title: "Font.Convert"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Font-Methode. Konvertiert das Font in ein anderes Format"
type: docs
weight: 160
url: /de/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Konvertiert die Schriftart in ein anderes Format.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fontType | FontType | Schriftformattyp, in den konvertiert werden soll. |

### Rückgabewert

Schrift in neues Format konvertiert.

## Hinweise

Hinweis: TTF- und CFF-Schriftarten werden jetzt nur noch unterstützt.

### Siehe auch

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


