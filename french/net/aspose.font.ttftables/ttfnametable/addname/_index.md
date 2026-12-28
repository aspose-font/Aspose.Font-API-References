---
title: "TtfNameTable.AddName"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfNameTable. Ajoute une entrée dans la table. La catégorie de données de chaîne à ajouter est spécifiée par le paramètre name"
type: docs
weight: 20
url: /fr/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Ajoute une entrée dans la table. La catégorie de données de chaîne à ajouter est spécifiée par le paramètre *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nameId | NameId | Identifiant de nom, catégorie de chaîne logique, spécifiée par l'énumération [`NameId`](../../ttfnametable.nameid/) |
| platformId | PlatformId | Identifiant de plateforme |
| platformSpecificId | Int32 | Identifiant d'encodage spécifique à la plateforme. Veuillez utiliser une valeur provenant de l'une de ces énumérations - [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). L'énumération à utiliser est définie par le contexte (paramètre *platformId*) |
| languageId | Int32 | Identifiant de langue. Veuillez utiliser une valeur provenant des énumérations [`MSLanguageId`](../../ttfnametable.mslanguageid/) ou [`MacLanguageId`](../../ttfnametable.maclanguageid/) selon le contexte, défini par le paramètre *platformId*. |
| name | Chaîne | Données de chaîne réelles |

### Voir aussi

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


