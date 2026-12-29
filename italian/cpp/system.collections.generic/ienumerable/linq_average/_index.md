---
title: "System::Collections::Generic::IEnumerable::LINQ_Average metodo"
linktitle: "LINQ_Average"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Average metodo. Calcola la media di una sequenza di valori numerici in C++."
type: docs
weight: 900
url: /it/cpp/system.collections.generic/ienumerable/linq_average/
---
## IEnumerable::LINQ_Average() method


Calcola la media di una sequenza di valori numerici.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Average()
```


### ReturnValue

La media dei valori nella sequenza.

## Vedi anche

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<Source, ResultType> &selector)
```

## Vedi anche

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<T, ResultType\>\&) method


Calcola la media di una sequenza di valori ottenuti invocando una funzione di trasformazione su ciascun elemento della sequenza di input.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<T, ResultType> &selector)
```


| Parametro | Descrizione |
| --- | --- |
| ResultType | Il tipo del valore restituito dal selettore. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Una funzione di trasformazione da applicare a ogni elemento. |

### ReturnValue

La media dei valori proiettati.

## Vedi anche

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
