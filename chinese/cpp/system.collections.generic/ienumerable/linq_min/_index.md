---
title: "System::Collections::Generic::IEnumerable::LINQ_Min 方法"
linktitle: "LINQ_Min"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Min 方法。返回序列在 C++ 中的最小元素。"
type: docs
weight: 2300
url: /zh/cpp/system.collections.generic/ienumerable/linq_min/
---
## IEnumerable::LINQ_Min() method


返回序列的最小元素。

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Min()
```


### ReturnValue

序列中的最小值。

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<Source, ResultType> &selector)
```

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<T, ResultType\>\&) method


对通用序列的每个元素调用转换函数并返回产生的最小值。

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<T, ResultType> &selector)
```


| 参数 | 描述 |
| --- | --- |
| ResultType | selector 返回的值的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | 一个用于对每个元素进行转换的函数。 |

### ReturnValue

序列中的最小值。

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
