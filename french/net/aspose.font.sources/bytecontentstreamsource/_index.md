---
title: "Classe ByteContentStreamSource"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Sources.ByteContentStreamSource. Représente une source de flux basée sur un flux de contenu"
type: docs
weight: 750
url: /fr/net/aspose.font.sources/bytecontentstreamsource/
---
## ByteContentStreamSource class

Représente une source de flux basée sur le flux de contenu.

```csharp
public class ByteContentStreamSource : StreamSource
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [ByteContentStreamSource](bytecontentstreamsource/)(byte[]) | Initialise un nouvel objet `ByteContentStreamSource`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Obtient ou définit le décalage à l'intérieur de la source. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../aspose.font.sources/bytecontentstreamsource/clone/)() | Clone l'objet ByteContentStreamSource. |
| override [GetFontStream](../../aspose.font.sources/bytecontentstreamsource/getfontstream/)() | Renvoie le flux du fichier de police. N'oubliez pas de fermer le flux après utilisation. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Les classes dérivées peuvent empêcher la fermeture du flux. Renvoie vrai si la source de flux souhaite que le flux soit fermé après utilisation. Sinon, renvoie faux. |

### Voir aussi

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


