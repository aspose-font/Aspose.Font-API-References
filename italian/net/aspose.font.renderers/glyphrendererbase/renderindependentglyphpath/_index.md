---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo GlyphRendererBase. Renderizza il glifo usando un percorso di glifo indipendente. La famiglia di funzioni RenderGlyph modifica il percorso del glifo durante il rendering. Questo porta alla necessità di ricaricare nuovamente questo glifo. Questa funzione utilizza una copia del percorso del glifo e non modifica il percorso originale, così lo stesso glifo può essere riutilizzato più volte. Questa versione della funzione è destinata all'uso con una cache di glifi."
type: docs
weight: 20
url: /it/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

Renderizza il glifo utilizzando un percorso di glifo indipendente. La famiglia di funzioni RenderGlyph() modifica il percorso del glifo durante il rendering. Ciò porta alla necessità di ricaricare nuovamente questo glifo. Questa funzione utilizza una copia del percorso del glifo e non modifica il percorso originale, quindi lo stesso glifo può essere riutilizzato più volte. Questa versione della funzione è destinata all'uso con la cache dei glifi.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font | IFont | Il font che contiene il glifo. |
| glyphId | GlyphId | Indice fisico del glifo all'interno del Font. Nota che questo non è un unicode. |
| glyph | Glifo | Glifo da renderizzare. |
| glyphPlacementMatrix | TransformationMatrix | Matrice applicata alle coordinate dei glifi. |

### Vedi anche

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


