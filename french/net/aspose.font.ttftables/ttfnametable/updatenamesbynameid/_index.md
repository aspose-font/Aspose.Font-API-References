---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfNameTable. Sélectionne tous les enregistrements liés à la catégorie de chaîne logique spécifiée par le paramètre nameId et met à jour les données de chaîne du champ name dans ces enregistrements. Les champs liés à la plateforme platformID, à l'ID d'encodage spécifique à la plateforme et à l'ID de langue Language ID ne sont pas affectés par cette méthode. Seules les données de chaîne du nom sont remplacées par un nouveau nom. Utilisez cette méthode avec prudence car elle remplacera les noms originaux pour toutes les plateformes et langues liées à nameId. Elle peut créer des conflits lorsque les noms originaux avaient des valeurs différentes, car l'opération de remplacement change toutes ces valeurs en une seule nouvelle. Et cette nouvelle valeur peut présenter une incohérence logique avec certaines plateformes et langues. Cette méthode est utile dans les cas où le nom original a une représentation unique pour toutes les plateformes et langues, par exemple lorsque les données de chaîne du nom sont en anglais."
type: docs
weight: 100
url: /fr/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Sélectionne tous les enregistrements liés à la catégorie logique de chaîne, spécifiée par le paramètre *nameId*, et met à jour le champ nom (données de chaîne) dans ces enregistrements. Les champs liés à la plateforme (platformID, Platform-specific encoding ID) et à la langue (Language ID) ne sont pas affectés par cette méthode. Seules les données de chaîne du nom sont remplacées par un nouveau nom. Utilisez cette méthode avec prudence, car elle remplacera les noms originaux pour toutes les plateformes et langues liées à *nameId*. Elle peut créer des conflits dans les cas où les noms originaux avaient des valeurs différentes, car l'opération de remplacement change toutes ces valeurs par une seule nouvelle. Et cette nouvelle valeur peut présenter une incohérence logique avec certaines plateformes et langues. Cette méthode est utile dans les cas où le nom original a une représentation unique pour toutes les plateformes et langues, par exemple lorsque les données de chaîne du nom sont en anglais.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nameId | NameId | Identifiant de nom, catégorie de chaîne logique, spécifiée par l'énumération [`NameId`](../../ttfnametable.nameid/) |
| newName | Chaîne | Nouveau nom ou nouvelles données de chaîne |

### Voir aussi

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


