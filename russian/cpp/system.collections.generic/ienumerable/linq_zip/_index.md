---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip метод"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font для C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip метод. Применяет указанную функцию к соответствующим элементам двух последовательностей, создавая последовательность результатов в C++."
type: docs
weight: 3900
url: /ru/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Применяет указанную функцию к соответствующим элементам двух последовательностей, создавая последовательность результатов.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Параметр | Описание |
| --- | --- |
| TSecond | Тип элементов второй входной последовательности. |
| TResult | Тип элементов результирующей последовательности. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| секунда | SharedPtr\<IEnumerable\<TSecond\>\> | Вторая последовательность для объединения. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | Функция, определяющая способ объединения элементов из двух последовательностей. |

### ReturnValue

Объект [System::Collections::Generic::IEnumerable](../), содержащий объединённые элементы двух входных последовательностей.

## См. также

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

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
