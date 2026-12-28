---
title: "IGlyphRenderer.RenderGlyph"
second_title: "Aspose.Font för .NET API-referens"
description: "IGlyphRenderer-metoden. Renderar glyf"
type: docs
weight: 10
url: /sv/net/aspose.font.renderers/iglyphrenderer/renderglyph/
---
## RenderGlyph(IFont, uint) {#renderglyph_3}

Renderar glyf.

```csharp
public void RenderGlyph(IFont font, uint glyphIndex)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphIndex | UInt32 | Fysisk glyfindex i teckensnittet. Observera att detta inte är en Unicode. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)

---

## RenderGlyph(IFont, uint, TransformationMatrix) {#renderglyph_4}

Renderar glyf.

```csharp
public void RenderGlyph(IFont font, uint glyphIndex, TransformationMatrix glyphPlacementMatrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphIndex | UInt32 | Fysisk glyfindex i teckensnittet. Observera att detta inte är en Unicode. |
| glyphPlacementMatrix | TransformationMatrix | Matris som tillämpas på glyfkoordinater. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)

---

## RenderGlyph(IFont, GlyphId) {#renderglyph}

Renderar glyf.

```csharp
public void RenderGlyph(IFont font, GlyphId glyphId)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphId | GlyphId | Fysisk glyfindex i teckensnittet. Observera att detta inte är en Unicode. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)

---

## RenderGlyph(IFont, GlyphId, TransformationMatrix) {#renderglyph_2}

Renderar glyf.

```csharp
public void RenderGlyph(IFont font, GlyphId glyphId, TransformationMatrix glyphPlacementMatrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphId | GlyphId | Fysisk glyfindex i teckensnittet. Observera att detta inte är en Unicode. |
| glyphPlacementMatrix | TransformationMatrix | Matris som tillämpas på glyfkoordinater. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)

---

## RenderGlyph(IFont, GlyphId, Glyph, TransformationMatrix) {#renderglyph_1}

Renderar glyf, ett mål med denna överlagrade version – att användas med cache för glyfer.

```csharp
public void RenderGlyph(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| teckensnitt | IFont | Teckensnittet som innehåller glyfen. |
| glyphId | GlyphId | Fysisk glyfindex i teckensnittet. Observera att detta inte är en Unicode. |
| glyf | Glyph | Glyf att rendera. |
| glyphPlacementMatrix | TransformationMatrix | Matris som tillämpas på glyfkoordinater. |

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* interface [IGlyphRenderer](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


