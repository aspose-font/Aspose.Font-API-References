---
title: "méthode System::Default"
linktitle: "Default"
second_title: "Aspose.Font pour C++"
description: "méthode System::Default. Retourne la référence à l'instance unique construite par défaut du type non-exception en C++."
type: docs
weight: 17800
url: /fr/cpp/system/default/
---
## System::Default() method


Retourne la référence à l'instance unique construite par défaut du type non-exception.

```cpp
template<typename T> std::enable_if<!IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Paramètre | Description |
| --- | --- |
| T | Le type dont l'instance est retournée |

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Default() method


Renvoie la référence à l'unique instance construite par défaut du type d'exception.

```cpp
template<typename T> std::enable_if<IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Paramètre | Description |
| --- | --- |
| T | Le type dont l'instance est retournée |

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
