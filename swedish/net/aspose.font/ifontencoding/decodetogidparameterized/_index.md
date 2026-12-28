---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontEncoding method. Parametriserad avkodningsmetod. Vissa typsnittstyper kan ha flera kodningsalgoritmer/kartor. Så används IEncodingParameters‑gränssnittet för att skapa konkreta typsnittskodningsparametrar"
type: docs
weight: 20
url: /sv/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Parametriserad avkodningsmetod. Vissa typsnittstyper kan ha flera kodningsalgoritmer/kartor. Så används [`IEncodingParameters`](../../iencodingparameters/)‑gränssnittet för att skapa konkreta typsnittskodningsparametrar.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| parameters | IEncodingParameters | Implementering av [`IEncodingParameters`](../../iencodingparameters/)‑gränssnittet. |
| charCode | UInt32 | Teckenkod för att få glyph identifier för. |

### Returvärde

Glyfid‑identifierare relaterad till den överförda teckenkoden.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


