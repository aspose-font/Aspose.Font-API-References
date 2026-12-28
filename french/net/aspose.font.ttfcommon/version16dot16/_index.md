---
title: "Classe Version16Dot16"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfCommon.Version16Dot16. Représente le type de données Version16Dot16."
type: docs
weight: 1010
url: /fr/net/aspose.font.ttfcommon/version16dot16/
---
## Version16Dot16 class

Représente le type de données Version16Dot16

```csharp
public class Version16Dot16 : ICloneable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Version16Dot16](version16dot16/#constructor)() | Constructeur |
| [Version16Dot16](version16dot16/#constructor_1)(ushort, ushort) | Constructeur |

## Propriétés

| Nom | Description |
| --- | --- |
| [MajorNumber](../../aspose.font.ttfcommon/version16dot16/majornumber/) { get; set; } | Obtient ou définit le numéro de version majeur. La valeur n’a de sens qu’en notation hexadécimale, par exemple la version 0,5 pour « maxp » dans les fichiers de police réels est de 4 octets : {0, 0, 80, 0}, qui a la représentation hexadécimale 0x00005000. Après lecture de cette version depuis le fichier de police, les numéros majeur et mineur de l’objet `Version16Dot16` seront respectivement 0 et 20480. Et ces valeurs sous forme hexadécimale sont 0x0000 et 0x5000. |
| [MinorNumber](../../aspose.font.ttfcommon/version16dot16/minornumber/) { get; set; } | Obtient ou définit le numéro de version mineur. La valeur n’a de sens qu’en notation hexadécimale, par exemple la version 0,5 pour « maxp » dans les fichiers de police réels est de 4 octets : {0, 0, 80, 0}, qui a la représentation hexadécimale 0x00005000. Après lecture de cette version depuis le fichier de police, les numéros majeur et mineur de l’objet `Version16Dot16` seront respectivement 0 et 20480. Et ces valeurs sous forme hexadécimale sont 0x0000 et 0x5000. |
| [RawBytes](../../aspose.font.ttfcommon/version16dot16/rawbytes/) { get; } | Obtient tous les bits bruts du numéro de version Version16Dot16 sous forme de tableau d’octets de taille 4 octets. |

## Méthodes

| Nom | Description |
| --- | --- |
| virtual [Clone](../../aspose.font.ttfcommon/version16dot16/clone/)() | Crée une copie de l’objet `Version16Dot16`. |
| override [ToString](../../aspose.font.ttfcommon/version16dot16/tostring/)() | Renvoie la valeur de version sous forme de chaîne formatée. Par exemple "0.5", "1.1", "3.0", etc. |

### Voir aussi

* namespace [Aspose.Font.TtfCommon](../../aspose.font.ttfcommon/)
* assembly [Aspose.Font](../../)


