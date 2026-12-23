---
title: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault method"
linktitle: "LINQ_FirstOrDefault"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault 方法。在 C++ 中返回序列的第一个元素，如果序列为空则返回默认值。"
type: docs
weight: 1800
url: /zh/cpp/system.collections.generic/ienumerable/linq_firstordefault/
---
## IEnumerable::LINQ_FirstOrDefault() method


返回序列的第一个元素，如果序列为空则返回默认值。

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault()
```


### ReturnValue

序列中的第一个元素，或在序列为空时返回默认构造的值。

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_FirstOrDefault(std::function\<bool(T)>) method


返回满足条件的序列的第一个元素，如果未找到则返回默认值。

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault(std::function<bool(T)> predicate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| predicate | std::function\<bool(T)> | 一个用于对每个元素进行条件测试的函数。 |

### ReturnValue

如果源为空或没有元素通过谓词指定的测试，则返回 default(T)；否则，返回源中第一个通过谓词测试的元素。

## 另请参阅

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
