---
title: "Classe NameIndexDataProvider"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.CffDataProviders.NameIndexDataProvider. Déclare la fonctionnalité d'accès à la structure CFF Name INDEX"
type: docs
weight: 90
url: /fr/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Déclare la fonctionnalité d'accès à la structure CFF Name INDEX.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | Le nombre d'objets dans la structure CFF INDEX. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Obtient/definit le nom de police à l'index spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Ajoute un nom de police à la structure Name INDEX. Utilisez cette méthode avec prudence car chaque nom de police dans la structure CFF Name INDEX doit avoir une structure DICT correspondante dans l'index Top DICT selon la spécification CFF. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Obtient le nom de la police à l'index spécifié. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Obtient tous les octets de la structure CFF INDEX. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Supprime le nom à l'index spécifié. Utilisez cette méthode avec prudence car chaque nom de police dans la structure CFF Name INDEX doit avoir une structure DICT correspondante dans l'index Top DICT selon la spécification CFF. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Définit le nom de police à l'index spécifié. |

### Voir aussi

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


