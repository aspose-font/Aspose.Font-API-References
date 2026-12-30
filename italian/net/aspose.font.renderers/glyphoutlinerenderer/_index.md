---
title: "Classe GlyphOutlineRenderer"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Renderers.GlyphOutlineRenderer. Rappresenta il renderer del contorno del glifo"
type: docs
weight: 610
url: /it/net/aspose.font.renderers/glyphoutlinerenderer/
---
## GlyphOutlineRenderer class

Rappresenta il renderer del contorno del glifo.

```csharp
public class GlyphOutlineRenderer : GlyphRendererBase
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GlyphOutlineRenderer](glyphoutlinerenderer/)(IGlyphOutlinePainter) | Inizializza un nuovo oggetto `GlyphOutlineRenderer`. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId) | Renderizza il glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint) | Renderizza il glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, TransformationMatrix) | Renderizza il glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, uint, TransformationMatrix) | Renderizza il glifo. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderizza il glifo, un obiettivo di questa versione sovraccaricata - da utilizzare con la cache per i glifi. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Renderizza il glifo utilizzando un percorso di glifo indipendente. La famiglia di funzioni RenderGlyph() modifica il percorso del glifo durante il rendering. Ciò porta alla necessità di ricaricare nuovamente questo glifo. Questa funzione utilizza una copia del percorso del glifo e non modifica il percorso originale, quindi lo stesso glifo può essere riutilizzato più volte. Questa versione della funzione è destinata all'uso con la cache dei glifi. |

### Vedi anche

* class [GlyphRendererBase](../glyphrendererbase/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


