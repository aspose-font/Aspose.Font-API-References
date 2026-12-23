---
title: "System::Collections::Generic::List::BinarySearch 方法"
linktitle: "BinarySearch"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::List::BinarySearch 方法。查找 C++ 中已排序列表中的项。"
type: docs
weight: 800
url: /zh/cpp/system.collections.generic/list/binarysearch/
---
## List::BinarySearch(const T\&) const method


在已排序的列表中查找项。

```cpp
int System::Collections::Generic::List<T>::BinarySearch(const T &item) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | const T\& | 要查找的项。 |

### ReturnValue

[Index](../../../system/index/) of the item in sorted list or complement of closest index.

## 另请参阅

* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## List::BinarySearch(const T\&, const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\&) const method


在已排序的列表中查找项。

```cpp
int System::Collections::Generic::List<T>::BinarySearch(const T &item, const SharedPtr<System::Collections::Generic::IComparer<T>> &comparer) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | const T\& | 要查找的项。 |
| comparer | const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\& | [Comparer](../../comparer/) 使用。 |

### ReturnValue

[Index](../../../system/index/) of the item in sorted list or complement of closest index.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IComparer](../../icomparer/)
* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## List::BinarySearch(int, int, const T\&, const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\&) const method


在已排序的列表中查找项。

```cpp
int System::Collections::Generic::List<T>::BinarySearch(int index, int count, const T &item, const SharedPtr<System::Collections::Generic::IComparer<T>> &comparer) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| index | int | [Range](../../../system/range/) 起始。 |
| count | int | [Range](../../../system/range/) 大小。 |
| item | const T\& | 要查找的项。 |
| comparer | const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\& | [Comparer](../../comparer/) 使用。 |

### ReturnValue

[Index](../../../system/index/) of the item in sorted list or complement of closest index.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IComparer](../../icomparer/)
* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
