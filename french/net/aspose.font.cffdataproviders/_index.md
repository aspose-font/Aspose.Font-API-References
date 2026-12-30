---
title: "Aspose.Font.CffDataProviders"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "L'espace de noms Aspose.Font.CffDataProviders fournit des classes utilisées pour récupérer et mettre à jour des données provenant de diverses structures CFF."
type: docs
weight: 30
url: /fr/net/aspose.font.cffdataproviders/
---
L'espace de noms **Aspose.Font.CffDataProviders** fournit des classes utilisées pour récupérer et mettre à jour les données provenant de diverses structures CFF.

## Classes

| Classe | Description |
| --- | --- |
| [NameIndexDataProvider](./nameindexdataprovider/) | Déclare la fonctionnalité d'accès à la structure CFF Name INDEX. |
| [PrivateDictDataProvider](./privatedictdataprovider/) | Déclare la fonctionnalité de lecture/mise à jour de la structure CFF Private DICT. |
| [StringIndexDataProvider](./stringindexdataprovider/) | Déclare la fonctionnalité d'accès à la structure CFF String INDEX. |
| [TopDictDataProvider](./topdictdataprovider/) | Déclare la fonctionnalité de lecture/mise à jour de la structure CFF Top DICT. |
## Interfaces

| Interface | Description |
| --- | --- |
| [ICffIndexDataProvider](./icffindexdataprovider/) | Interface de base pour accéder aux structures INDEX des polices CFF. |
## Énumération

| Énumération | Description |
| --- | --- |
| [CffIndexProviderType](./cffindexprovidertype/) | Spécifie les structures INDEX prises en charge par la famille d’interfaces du fournisseur d’index. |
| [CffUpdateStringIndexStrategy](./cffupdatestringindexstrategy/) | Spécifie comment ajouter des chaînes au stockage CFF String INDEX. Lorsque nous essayons d’ajouter une chaîne dans le CFF String INDEX, il peut arriver que cette chaîne soit déjà présente dans le String INDEX. En utilisant l’option SearchForDuplicates, nous pouvons forcer la recherche dans le String INDEX afin de détecter si cette chaîne est déjà présente ou non. Cette approche économise de l’espace dans la structure String INDEX, mais nécessite plus de temps pour ajouter la chaîne. |


