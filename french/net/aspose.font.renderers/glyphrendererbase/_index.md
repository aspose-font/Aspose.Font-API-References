---
title: "Classe GlyphRendererBase"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.Renderers.GlyphRendererBase classe. Représente la classe de base pour les rendus de glyphes"
type: docs
weight: 620
url: /fr/net/aspose.font.renderers/glyphrendererbase/
---
## GlyphRendererBase class

Représente la classe de base pour les rendus de glyphes.

```csharp
public abstract class GlyphRendererBase : IGlyphRenderer
```

## Méthodes

| Nom | Description |
| --- | --- |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph)(IFont, GlyphId) | Rend le glyphe. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_3)(IFont, uint) | Rend le glyphe. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_2)(IFont, GlyphId, TransformationMatrix) | Rend le glyphe. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_4)(IFont, uint, TransformationMatrix) | Rend le glyphe. |
| [RenderGlyph](../../aspose.font.renderers/glyphrendererbase/renderglyph/#renderglyph_1)(IFont, GlyphId, Glyph, TransformationMatrix) | Rend le glyphe, un objectif de cette version surchargée - à utiliser avec le cache des glyphes. |
| [RenderIndependentGlyphPath](../../aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/)(IFont, GlyphId, Glyph, TransformationMatrix) | Rend le glyphe en utilisant un chemin de glyphe indépendant. La famille de fonctions RenderGlyph() modifie le chemin du glyphe lors du rendu. Cela entraîne la nécessité de recharger ce glyphe à nouveau. Cette fonction utilise une copie du chemin du glyphe et ne modifie pas le chemin original, de sorte que le même glyphe puisse être réutilisé plusieurs fois. Cette version de la fonction est destinée à être utilisée avec le cache des glyphes. |

### Voir aussi

* interface [IGlyphRenderer](../iglyphrenderer/)
* namespace [Aspose.Font.Renderers](../../aspose.font.renderers/)
* assembly [Aspose.Font](../../)


