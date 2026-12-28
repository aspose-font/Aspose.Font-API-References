---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontEncoding-Methode. Parametrisierte Dekodiermethode. Einige Fonttypen können mehrere Kodierungsalgorithmen/Karten haben. Daher wird das IEncodingParameters‑Interface verwendet, um konkrete Font‑Kodierungsparameter zu erstellen"
type: docs
weight: 20
url: /de/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Parametrisierte Dekodiermethode. Einige Fonttypen können mehrere Kodierungsalgorithmen/Karten haben. Daher wird das [`IEncodingParameters`](../../iencodingparameters/)‑Interface verwendet, um konkrete Font‑Kodierungsparameter zu erstellen.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| parameters | IEncodingParameters | Implementierung des [`IEncodingParameters`](../../iencodingparameters/)‑Interfaces. |
| charCode | UInt32 | Zeichencode, um den Glyphen-Identifikator zu erhalten. |

### Rückgabewert

Glyph‑Bezeichner, der dem übergebenen Zeichencode zugeordnet ist.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


