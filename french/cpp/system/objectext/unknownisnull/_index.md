---
title: "System::ObjectExt::UnknownIsNull méthode"
linktitle: "UnknownIsNull"
second_title: "Aspose.Font pour C++"
description: "System::ObjectExt::UnknownIsNull méthode. Vérifie si l'objet de type inconnu est nullptr. Surcharge pour les types scalaires en C++."
type: docs
weight: 1900
url: /fr/cpp/system/objectext/unknownisnull/
---
## ObjectExt::UnknownIsNull(T) method


Vérifie si l'objet de type inconnu est nullptr. Surcharge pour les types scalaires.

```cpp
template<typename T> static std::enable_if<std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| Paramètre | Description |
| --- | --- |
| T | type [Object](../../object/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| obj | T | à vérifier [Object](../../object/). |

### ReturnValue

Renvoie toujours faux.

## Voir aussi

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::UnknownIsNull(T) method


Vérifie si l'objet de type inconnu est nullptr. Surcharge pour les types non scalaires.

```cpp
template<typename T> static std::enable_if<!std::is_scalar<T>::value, bool>::type System::ObjectExt::UnknownIsNull(T obj)
```


| Paramètre | Description |
| --- | --- |
| T | type [Object](../../object/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| obj | T | à vérifier [Object](../../object/). |

### ReturnValue

Vrai si 'obj == nullptr' est vrai, sinon faux.

## Voir aussi

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
