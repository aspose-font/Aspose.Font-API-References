---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip méthode"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font pour C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip méthode. Applique une fonction spécifiée aux éléments correspondants de deux séquences, produisant une séquence des résultats en C++."
type: docs
weight: 3900
url: /fr/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Applique une fonction spécifiée aux éléments correspondants de deux séquences, produisant une séquence des résultats.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Paramètre | Description |
| --- | --- |
| TSecond | Le type des éléments de la deuxième séquence d'entrée. |
| TResult | Le type des éléments de la séquence résultat. |

| Paramètre | Type | Description |
| --- | --- | --- |
| seconde | SharedPtr\<IEnumerable\<TSecond\>\> | La deuxième séquence à fusionner. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | Une fonction qui spécifie comment fusionner les éléments des deux séquences. |

### ReturnValue

Un [System::Collections::Generic::IEnumerable](../) qui contient les éléments fusionnés de deux séquences d'entrée.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) method




```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<TFirst, TSecond, TResult> &resultSelector)
```

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
