---
title: "System::Collections::Generic::IEnumerable::LINQ_Single 方法"
linktitle: "LINQ_Single"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Single 方法。返回序列的唯一元素，如果元素为零个或多于一个，则在 C++ 中抛出异常。"
type: docs
weight: 3100
url: /zh/cpp/system.collections.generic/ienumerable/linq_single/
---
## IEnumerable::LINQ_Single() method


返回序列的唯一元素，如果元素为零个或多于一个则抛出异常。

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_Single()
```


### ReturnValue

序列的唯一元素

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Single(const Func\<T, bool\>\&) method


返回满足条件的序列唯一元素，如果此类元素为零个或多于一个则抛出异常。

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_Single(const Func<T, bool> &predicate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| predicate | const Func\<T, bool\>\& | 一个用于对每个元素进行条件测试的函数。 |

### ReturnValue

序列的唯一元素

## 另请参阅

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
