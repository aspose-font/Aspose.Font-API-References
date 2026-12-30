---
title: "Méthode System::Get"
linktitle: "Get"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Get. Fonction pour obtenir le N-ième élément du tuple donné. Surcharge pour l'objet de base en C++."
type: docs
weight: 22300
url: /fr/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


Fonction pour obtenir le N-ième élément du tuple donné. Surcharge pour l'objet de base.

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| Paramètre | Description |
| --- | --- |
| N | indice de l'élément. |

| Paramètre | Type | Description |
| --- | --- | --- |
| objet | const SharedPtr\<Object\>\& | objet à inspecter. |

### ReturnValue

valeur du N-ième élément du tuple convertie en objet.

## Voir aussi

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


Fonction pour obtenir le N-ième élément du tuple donné. Surcharge pour les pointeurs partagés.

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| Paramètre | Description |
| --- | --- |
| N | indice de l'élément. |
| T | type de l'objet inspecté. |

| Paramètre | Type | Description |
| --- | --- | --- |
| objet | const SharedPtr\<T\>\& | objet à inspecter. |

### ReturnValue

valeur du N-ième élément du tuple.

## Voir aussi

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


Fonction pour obtenir le N-ième élément du tuple donné. Surcharge pour les objets avec la méthode Deconstruct.

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| Paramètre | Description |
| --- | --- |
| N | indice de l'élément. |
| T | type de l'objet inspecté. |

| Paramètre | Type | Description |
| --- | --- | --- |
| objet | const T\& | objet à inspecter. |

### ReturnValue

valeur du N-ième élément du tuple.

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


Obtient le N-ième élément du tuple de valeurs.

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| Paramètre | Description |
| --- | --- |
| N | indice de l'élément. |
| Args | éléments du tuple. |

| Paramètre | Type | Description |
| --- | --- | --- |
| tuple | const ValueTuple\<Args...\>\& | tuple dont on veut extraire l'élément. |

### ReturnValue

valeur du N-ième élément du tuple.

## Voir aussi

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


Implémentation des expressions collection[index].

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| Paramètre | Description |
| --- | --- |
| T | Type de collection. |

| Paramètre | Type | Description |
| --- | --- | --- |
| collection | T\& | Objet de collection. |
| index | const Index\& | Indice d'élément de type [System.Index](../index/). |

### ReturnValue

Élément de collection à l'offset calculé.

## Voir aussi

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


Renvoie une tranche de la collection spécifiée définie par la plage fournie.

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| collection | T\& | La collection à découper. |
| plage | const Range\& | La plage spécifiant les limites de la tranche. |

### ReturnValue

Une vue ou tranche de la collection à partir de l'offset de départ calculé et de la longueur.

## Voir aussi

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
