---
title: "System::Text::CodePagesEncodingProvider::GetEncoding méthode"
linktitle: "GetEncoding"
second_title: "Aspose.Font pour C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding méthode. Obtient l'encodage associé au nom spécifié en C++."
type: docs
weight: 200
url: /fr/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Obtient l'encodage associé au nom spécifié.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| nom | const String\& | Le nom de l'encodage à récupérer. |

### ReturnValue

Un pointeur partagé vers l'objet [Encoding](../../encoding/) associé au nom spécifié, ou nullptr si l'encodage n'est pas pris en charge par ce fournisseur.
## Remarques



Remplace la méthode de la classe de base pour fournir une résolution d'encodage spécifique à la page de code.

## Voir aussi

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Obtient l'encodage associé à l'identifiant de page de code spécifié.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| codepage | int | L'identifiant de la page de code de l'encodage à récupérer. |

### ReturnValue

Un pointeur partagé vers l'objet [Encoding](../../encoding/) associé à la page de code spécifiée, ou nullptr si l'encodage n'est pas pris en charge par ce fournisseur.
## Remarques



Remplace la méthode de la classe de base pour fournir une résolution d'encodage spécifique à la page de code.

## Voir aussi

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
