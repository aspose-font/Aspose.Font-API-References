---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip metodo"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip metodo. Applica una funzione specificata agli elementi corrispondenti di due sequenze, producendo una sequenza dei risultati in C++."
type: docs
weight: 3900
url: /it/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Applica una funzione specificata agli elementi corrispondenti di due sequenze, producendo una sequenza dei risultati.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Parametro | Descrizione |
| --- | --- |
| TSecond | Il tipo degli elementi della seconda sequenza di input. |
| TResult | Il tipo degli elementi della sequenza risultato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| secondo | SharedPtr\<IEnumerable\<TSecond\>\> | La seconda sequenza da unire. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | Una funzione che specifica come unire gli elementi delle due sequenze. |

### ReturnValue

Un [System::Collections::Generic::IEnumerable](../) che contiene gli elementi uniti di due sequenze di input.

## Vedi anche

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

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
