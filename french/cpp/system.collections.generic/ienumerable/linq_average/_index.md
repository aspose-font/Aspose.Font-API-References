---
title: "Méthode System::Collections::Generic::IEnumerable::LINQ_Average"
linktitle: "LINQ_Average"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Collections::Generic::IEnumerable::LINQ_Average. Calcule la moyenne d'une séquence de valeurs numériques en C++."
type: docs
weight: 900
url: /fr/cpp/system.collections.generic/ienumerable/linq_average/
---
## IEnumerable::LINQ_Average() method


Calcule la moyenne d'une séquence de valeurs numériques.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Average()
```


### ReturnValue

La moyenne des valeurs de la séquence.

## Voir aussi

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<Source, ResultType> &selector)
```

## Voir aussi

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<T, ResultType\>\&) method


Calcule la moyenne d'une séquence de valeurs obtenues en invoquant une fonction de transformation sur chaque élément de la séquence d'entrée.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<T, ResultType> &selector)
```


| Paramètre | Description |
| --- | --- |
| ResultType | Le type de la valeur renvoyée par le sélecteur. |

| Paramètre | Type | Description |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Une fonction de transformation à appliquer à chaque élément. |

### ReturnValue

La moyenne des valeurs projetées.

## Voir aussi

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
