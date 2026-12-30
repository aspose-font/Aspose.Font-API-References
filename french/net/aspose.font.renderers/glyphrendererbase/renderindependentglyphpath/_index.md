---
title: "GlyphRendererBase.RenderIndependentGlyphPath"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode GlyphRendererBase. Rend le glyphe en utilisant un chemin de glyphe indépendant. La famille de fonctions RenderGlyph modifie le chemin du glyphe lors du rendu. Cela entraîne la nécessité de recharger ce glyphe à nouveau. Cette fonction utilise une copie du chemin du glyphe et ne modifie pas le chemin original du glyphe, de sorte que le même glyphe puisse être réutilisé plusieurs fois. Cette version de la fonction est destinée à être utilisée avec un cache de glyphes."
type: docs
weight: 20
url: /fr/net/aspose.font.renderers/glyphrendererbase/renderindependentglyphpath/
---
## GlyphRendererBase.RenderIndependentGlyphPath method

Rend le glyphe en utilisant un chemin de glyphe indépendant. La famille de fonctions RenderGlyph() modifie le chemin du glyphe lors du rendu. Cela entraîne la nécessité de recharger ce glyphe à nouveau. Cette fonction utilise une copie du chemin du glyphe et ne modifie pas le chemin original, de sorte que le même glyphe puisse être réutilisé plusieurs fois. Cette version de la fonction est destinée à être utilisée avec le cache des glyphes.

```csharp
public void RenderIndependentGlyphPath(IFont font, GlyphId glyphId, Glyph glyph, 
    TransformationMatrix glyphPlacementMatrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| font | IFont | La police qui contient le glyphe. |
| glyphId | GlyphId | Indice physique du glyphe à l'intérieur du Font. Notez que ce n'est pas un unicode. |
| glyphe | Glyphe | Glyphe à rendre. |
| glyphPlacementMatrix | TransformationMatrix | Matrice appliquée aux coordonnées du glyphe. |

### Voir aussi

* interface [IFont](../../../aspose.font/ifont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TransformationMatrix](../../../aspose.font/transformationmatrix/)
* class [GlyphRendererBase](../)
* namespace [Aspose.Font.Renderers](../../../aspose.font.renderers/)
* assembly [Aspose.Font](../../../)


