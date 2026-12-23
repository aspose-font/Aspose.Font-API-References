---
title: "System::Collections::Generic::IEnumerable::LINQ_Sum method"
linktitle: "LINQ_Sum"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Sum 方法。计算序列中所有元素的总和（C++）。"
type: docs
weight: 3400
url: /zh/cpp/system.collections.generic/ienumerable/linq_sum/
---
## IEnumerable::LINQ_Sum() method


计算序列中所有元素的总和。

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Sum()
```


### ReturnValue

所有值的总和。

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Sum(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<Source, ResultType> &selector)
```

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Sum(const Func\<T, ResultType\>\&) method


计算序列中所有元素的总和。

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<T, ResultType> &selector)
```


| 参数 | 描述 |
| --- | --- |
| ResultType | selector 返回的值的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | 一个用于对每个元素进行转换的函数。 |

### ReturnValue

所有值的总和。

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
