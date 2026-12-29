---
title: "Enum CffUpdateStringIndexStrategy"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy enum. Spécifie comment ajouter des chaînes au stockage CFF String INDEX. Lorsque nous essayons d'ajouter une chaîne dans CFF String INDEX, il peut arriver que cette chaîne soit déjà présente dans String INDEX. En utilisant l'option SearchForDuplicates, nous pouvons forcer la recherche dans String INDEX pour détecter si cette chaîne est déjà présente ou non. Cette approche économise de l'espace dans la structure String INDEX mais nécessite plus de temps pour ajouter la chaîne"
type: docs
weight: 70
url: /fr/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

Spécifie comment ajouter des chaînes au stockage CFF String INDEX. Lorsque nous essayons d’ajouter une chaîne dans le CFF String INDEX, il peut arriver que cette chaîne soit déjà présente dans le String INDEX. En utilisant l’option SearchForDuplicates, nous pouvons forcer la recherche dans le String INDEX afin de détecter si cette chaîne est déjà présente ou non. Cette approche économise de l’espace dans la structure String INDEX, mais nécessite plus de temps pour ajouter la chaîne.

```csharp
public enum CffUpdateStringIndexStrategy
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| SearchForDuplicates | `0` | Spécifie que la recherche de la chaîne à ajouter doit être effectuée dans la structure String INDEX afin d'éviter d'ajouter des doublons. |
| AddStringAsIs | `1` | Spécifie qu'aucune vérification de doublons ne doit être effectuée lors de l'ajout d'une chaîne. Cette approche est plus rapide, mais peut entraîner une utilisation inefficace de la mémoire pour String INDEX. |

### Voir aussi

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


