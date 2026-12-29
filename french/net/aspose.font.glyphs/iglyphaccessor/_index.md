---
title: "Interface IGlyphAccessor"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Interface Aspose.Font.Glyphs.IGlyphAccessor. Définit la fonctionnalité permettant de récupérer les identifiants de glyphes spécifiés et les glyphes"
type: docs
weight: 500
url: /fr/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Définit la fonctionnalité permettant de récupérer les identifiants de glyphe spécifiés et les glyphes.

```csharp
public interface IGlyphAccessor
```

## Propriétés

| Nom | Description |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Spécification du type d'identifiant de glyphe. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Renvoie tous les identifiants de glyphes disponibles dans la police. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Renvoie le glyphe par son identifiant. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. GlyphId – objet dérivé. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Obtenir la représentation des glyphes pour le texte. |

### Voir aussi

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


