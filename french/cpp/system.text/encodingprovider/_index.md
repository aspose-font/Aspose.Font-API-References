---
title: "Classe System::Text::EncodingProvider"
linktitle: "EncodingProvider"
second_title: "Aspose.Font pour C++"
description: "Classe System::Text::EncodingProvider. Représente une classe de base pour les fournisseurs d'encodage qui fournissent des informations de codage de caractères en C++."
type: docs
weight: 2100
url: /fr/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Représente une classe de base pour les fournisseurs d'encodage qui fournissent des informations d'encodage de caractères.

```cpp
class EncodingProvider : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Obtient l'encodage associé au nom spécifié. |
| virtual [GetEncoding](./getencoding/)(int) | Obtient l'encodage associé à l'identifiant de page de code spécifié. |
## Remarques


Les classes dérivées remplacent les méthodes GetEncoding pour fournir la prise en charge d'encodages de caractères spécifiques ou pour remplacer le comportement de résolution d'encodage par défaut du système.
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
