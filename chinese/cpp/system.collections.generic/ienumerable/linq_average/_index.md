---
title: "System::Collections::Generic::IEnumerable::LINQ_Average 方法"
linktitle: "LINQ_Average"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Average 方法。计算 C++ 中数值序列的平均值。"
type: docs
weight: 900
url: /zh/cpp/system.collections.generic/ienumerable/linq_average/
---
## IEnumerable::LINQ_Average() method


计算数值序列的平均值。

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Average()
```


### ReturnValue

序列中数值的平均值。

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<Source, ResultType> &selector)
```

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<T, ResultType\>\&) method


计算通过对输入序列的每个元素调用转换函数获得的值序列的平均值。

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<T, ResultType> &selector)
```


| 参数 | 描述 |
| --- | --- |
| ResultType | selector 返回的值的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | 一个用于对每个元素进行转换的函数。 |

### ReturnValue

投影值的平均值。

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
