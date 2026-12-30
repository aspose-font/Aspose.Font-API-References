---
title: "Classe FileSystemStreamSource"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.Sources.FileSystemStreamSource class. Représente une source de flux basée sur le système de fichiers"
type: docs
weight: 760
url: /fr/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Représente une source de flux basée sur le système de fichiers.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Initialise un nouvel objet `FileSystemStreamSource`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Obtient ou définit le nom du fichier. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Obtient ou définit le décalage à l'intérieur de la source. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Clone l'objet FileSystemStreamSource. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Renvoie le flux du fichier de police. N'oubliez pas de fermer le flux après utilisation. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Les classes dérivées peuvent empêcher la fermeture du flux. Renvoie vrai si la source de flux souhaite que le flux soit fermé après utilisation. Sinon, renvoie faux. |

### Voir aussi

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


