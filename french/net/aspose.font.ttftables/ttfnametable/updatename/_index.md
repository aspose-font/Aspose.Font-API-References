---
title: "TtfNameTable.UpdateName"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfNameTable. Met à jour le nom dans les enregistrements liés à la combinaison de plateforme spécifiée composée de platformId et platformSpecificId, catégorie nameId et langue languageId."
type: docs
weight: 90
url: /fr/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Met à jour le nom dans le(s) enregistrement(s) lié(s) à la plateforme spécifiée (combinaison de platformId et platformSpecificId), à la catégorie (nameId) et à la langue (languageId).

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| platformId | PlatformId | Identifiant de plateforme |
| platformSpecificId | UInt16 | Identifiant d'encodage spécifique à la plateforme |
| nameId | NameId | Identifiant de nom, catégorie de chaîne logique, spécifiée par l'énumération [`NameId`](../../ttfnametable.nameid/) |
| languageId | UInt16 | Identifiant de langue |
| newName | Chaîne | Nouveau nom ou nouvelles données de chaîne |

### Voir aussi

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


