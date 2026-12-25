---
title: "System::Array::IndexOf méthode"
linktitle: "IndexOf"
second_title: "Aspose.Font pour C++"
description: "System::Array::IndexOf méthode. Détermine l'index de la première occurrence de l'élément spécifié dans le tableau en C++."
type: docs
weight: 2900
url: /fr/cpp/system/array/indexof/
---
## Array::IndexOf(const T\&) const method


Détermine l'index de la première occurrence de l'élément spécifié dans le tableau.

```cpp
virtual int System::Array<T>::IndexOf(const T &item) const override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| élément | const T\& | Index de l'élément à déterminer |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Voir aussi

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


Détermine l'index de la première occurrence de l'élément spécifié dans le tableau.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value)
```


| Paramètre | Description |
| --- | --- |
| ArrayType | Type des éléments dans le tableau cible |
| ValueType | type de l'élément à rechercher dans le tableau |

| Paramètre | Type | Description |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) pour rechercher l'élément spécifié |
| valeur | const ValueType\& | Index de l'élément à déterminer |

### ReturnValue

[Index](../../index/) of the first occurrence specified item if the item is found, otherwise -1

## Voir aussi

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


Détermine l'index de la première occurrence de l'élément spécifié dans le tableau à partir de l'index spécifié.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex)
```


| Paramètre | Description |
| --- | --- |
| ArrayType | Type des éléments dans le tableau cible |
| ValueType | type de l'élément à rechercher dans le tableau |

| Paramètre | Type | Description |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) pour rechercher l'élément spécifié |
| valeur | const ValueType\& | Index de l'élément à déterminer |
| startIndex | int | [Index](../../index/) à partir duquel la recherche commence |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Voir aussi

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


Détermine l'index de la première occurrence de l'élément spécifié dans une plage d'éléments du tableau définie par l'index de départ et le nombre d'éléments dans la plage.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| Paramètre | Description |
| --- | --- |
| ArrayType | Type des éléments dans le tableau cible |
| ValueType | type de l'élément à rechercher dans le tableau |

| Paramètre | Type | Description |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) pour rechercher l'élément spécifié |
| valeur | const ValueType\& | Index de l'élément à déterminer |
| startIndex | int | [Index](../../index/) à partir duquel la recherche commence |
| count | int | Nombre d'éléments de la plage à rechercher |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Voir aussi

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
