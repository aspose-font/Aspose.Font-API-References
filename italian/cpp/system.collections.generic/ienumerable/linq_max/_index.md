---
title: "System::Collections::Generic::IEnumerable::LINQ_Max metodo"
linktitle: "LINQ_Max"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Max metodo. Restituisce l'elemento massimo della sequenza in C++."
type: docs
weight: 2200
url: /it/cpp/system.collections.generic/ienumerable/linq_max/
---
## IEnumerable::LINQ_Max() method


Restituisce l'elemento massimo della sequenza.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Max()
```


### ReturnValue

Il valore massimo nella sequenza.

## Vedi anche

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<Source, ResultType> &selector)
```

## Vedi anche

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<T, ResultType\>\&) method


Invoca una funzione di trasformazione su ogni elemento di una sequenza generica e restituisce il valore massimo risultante.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<T, ResultType> &selector)
```


| Parametro | Descrizione |
| --- | --- |
| ResultType | Il tipo del valore restituito dal selettore. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Una funzione di trasformazione da applicare a ogni elemento. |

### ReturnValue

Il valore massimo nella sequenza.

## Vedi anche

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
