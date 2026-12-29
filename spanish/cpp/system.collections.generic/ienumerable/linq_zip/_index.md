---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip método"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font para C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip método. Aplica una función especificada a los elementos correspondientes de dos secuencias, produciendo una secuencia de resultados en C++."
type: docs
weight: 3900
url: /es/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Aplica una función especificada a los elementos correspondientes de dos secuencias, produciendo una secuencia de resultados.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Parámetro | Descripción |
| --- | --- |
| TSecond | El tipo de los elementos de la segunda secuencia de entrada. |
| TResult | El tipo de los elementos de la secuencia de resultados. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| segundo | SharedPtr\<IEnumerable\<TSecond\>\> | La segunda secuencia a combinar. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | Una función que especifica cómo combinar los elementos de las dos secuencias. |

### ReturnValue

Un [System::Collections::Generic::IEnumerable](../) que contiene los elementos combinados de dos secuencias de entrada.

## Ver también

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

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
