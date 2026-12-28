---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfNameTable. Extrait toutes les chaînes multilingues de l'objet mlNames passé et crée une structure NameRecord correspondante pour chaque chaîne extraite en utilisant les paramètres passés platformId, platformSpecificId et nameId. La valeur du champ languageID est extraite de l'objet mlNames. Le nouvel enregistrement créé est ajouté à la table. Si un enregistrement qui coïncide avec le nouvellement créé par les champs platformID, platformSpecificID, nameID et langugeId est trouvé, alors le nouvel enregistrement ne sera pas ajouté et seules les données de chaîne seront mises à jour pour l'enregistrement existant."
type: docs
weight: 10
url: /fr/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Extrait toutes les chaînes multilingues de l'objet *mlNames* passé et crée la structure NameRecord correspondante pour chaque chaîne extraite en utilisant les paramètres passés *platformId*, *platformSpecificId* et *nameId*. La valeur du champ languageID est extraite de l'objet *mlNames*. Le nouveau enregistrement créé est ajouté à la table. Si un enregistrement qui coïncide avec le nouvellement créé par les champs platformID, platformSpecificID, nameID et languageId est trouvé, alors le nouvel enregistrement ne sera pas ajouté et seules les données de chaîne seront mises à jour pour l'enregistrement existant.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mlNames | MultiLanguageString | Chaîne multilingue |
| platformId | PlatformId | Identifiant de plateforme |
| platformSpecificId | UInt16 | Identifiant d'encodage spécifique à la plateforme |
| nameId | NameId | Identifiant de nom, catégorie de chaîne logique, spécifiée par l'énumération [`NameId`](../../ttfnametable.nameid/) |

### Voir aussi

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


