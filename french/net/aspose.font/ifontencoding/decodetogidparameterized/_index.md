---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontEncoding. Méthode de décodage paramétrée. Certains types de police peuvent avoir plusieurs algorithmes/cartes d'encodage. Ainsi, l'interface IEncodingParameters est utilisée pour créer des paramètres d'encodage de police concrets."
type: docs
weight: 20
url: /fr/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Méthode de décodage paramétrée. Certains types de police peuvent avoir plusieurs algorithmes/cartes d'encodage. Ainsi, l'interface [`IEncodingParameters`](../../iencodingparameters/) est utilisée pour créer des paramètres d'encodage de police concrets.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| parameters | IEncodingParameters | Implémentation de l'interface [`IEncodingParameters`](../../iencodingparameters/). |
| charCode | UInt32 | Code de caractère pour obtenir l'identifiant du glyphe. |

### Valeur de retour

Identifiant de glyphe lié au code caractère fourni.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


