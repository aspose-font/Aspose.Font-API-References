---
title: "System::Text::EncodingProvider::GetEncoding méthode"
linktitle: "GetEncoding"
second_title: "Aspose.Font pour C++"
description: "System::Text::EncodingProvider::GetEncoding méthode. Obtient l'encodage associé au nom spécifié en C++."
type: docs
weight: 100
url: /fr/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Obtient l'encodage associé au nom spécifié.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| nom | const String\& | Le nom de l'encodage à récupérer. |

### ReturnValue

Un pointeur partagé vers l'objet [Encoding](../../encoding/) associé au nom spécifié, ou nullptr si l'encodage n'est pas pris en charge par ce fournisseur.
## Remarques



Cette méthode est destinée à être remplacée dans une classe dérivée.

## Voir aussi

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Obtient l'encodage associé à l'identifiant de page de code spécifié.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| codepage | int | L'identifiant de la page de code de l'encodage à récupérer. |

### ReturnValue

Un pointeur partagé vers l'objet [Encoding](../../encoding/) associé à la page de code spécifiée, ou nullptr si l'encodage n'est pas pris en charge par ce fournisseur.
## Remarques



Cette méthode est destinée à être remplacée dans une classe dérivée.

## Voir aussi

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
