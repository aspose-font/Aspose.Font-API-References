---
title: "Classe System::Text::CodePagesEncodingProvider"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font pour C++"
description: "Classe System::Text::CodePagesEncodingProvider. Représente un fournisseur d'encodage qui fournit des encodages pour des pages de codes spécifiques en C++."
type: docs
weight: 200
url: /fr/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Représente un fournisseur d'encodage qui fournit des encodages pour des pages de code spécifiques.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Méthodes

| Méthode | Description |
| --- | --- |
| static [get_Instance](./get_instance/)() | Obtient l'instance singleton du [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Obtient l'encodage associé au nom spécifié. |
| [GetEncoding](./getencoding/)(int) override | Obtient l'encodage associé à l'identifiant de page de code spécifié. |
## Remarques


Cette classe est généralement utilisée pour enregistrer et récupérer des encodages pour les pages de codes [Windows](../../system.windows/) (par ex., Windows-1252, ISO-8859-1) qui ne sont pas prises en charge par défaut dans la classe standard [Encoding](../encoding/) et qui ne sont disponibles que dans le .NET Framework de bureau.
## Voir aussi

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
