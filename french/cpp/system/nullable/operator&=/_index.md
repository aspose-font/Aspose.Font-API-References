---
title: "System::Nullable::operator&= méthode"
linktitle: "operator&="
second_title: "Aspose.Font pour C++"
description: "System::Nullable::operator&= méthode. Applique operator&=() à la valeur représentée par l'objet actuel en utilisant la valeur spécifiée comme argument côté droit en C++."
type: docs
weight: 1100
url: /fr/cpp/system/nullable/operator&=/
---
## Nullable::operator&= method


Applique [operator&=()](./) à la valeur représentée par l'objet actuel en utilisant la valeur spécifiée comme argument côté droit.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator&=(bool other)
```


| Paramètre | Description |
| --- | --- |
| T1 | Le paramètre de modèle pour faire fonctionner SFINAE. |

| Paramètre | Type | Description |
| --- | --- | --- |
| other | bool | Une valeur booléenne qui est utilisée comme valeur du côté droit de l'[operator&=()](./) appliqué à la valeur représentée par l'objet actuel. |

### ReturnValue

Une référence à l'objet lui-même.

## Voir aussi

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
