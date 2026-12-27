---
title: "System::Collections::Generic::IEnumerable::LINQ_Min método"
linktitle: "LINQ_Min"
second_title: "Aspose.Font para C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Min método. Devuelve el elemento mínimo de la secuencia en C++."
type: docs
weight: 2300
url: /es/cpp/system.collections.generic/ienumerable/linq_min/
---
## IEnumerable::LINQ_Min() method


Devuelve el elemento mínimo de la secuencia.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Min()
```


### ReturnValue

El valor mínimo en la secuencia.

## Ver también

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<Source, ResultType> &selector)
```

## Ver también

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<T, ResultType\>\&) method


Invoca una función de transformación en cada elemento de una secuencia genérica y devuelve el valor mínimo resultante.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<T, ResultType> &selector)
```


| Parámetro | Descripción |
| --- | --- |
| ResultType | El tipo del valor devuelto por el selector. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Una función de transformación para aplicar a cada elemento. |

### ReturnValue

El valor mínimo en la secuencia.

## Ver también

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
