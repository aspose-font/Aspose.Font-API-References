---
title: "System::Array::IndexOf 方法"
linktitle: "IndexOf"
second_title: "Aspose.Font 适用于 C++"
description: "System::Array::IndexOf 方法。确定指定项在数组中第一次出现的索引（在 C++ 中）。"
type: docs
weight: 2900
url: /zh/cpp/system/array/indexof/
---
## Array::IndexOf(const T\&) const method


确定数组中指定项第一次出现的索引。

```cpp
virtual int System::Array<T>::IndexOf(const T &item) const override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | const T\& | 要确定的项索引 |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## 另请参阅

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


确定数组中指定项第一次出现的索引。

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value)
```


| 参数 | 描述 |
| --- | --- |
| ArrayType | 目标数组中元素的类型 |
| ValueType | 数组中要搜索的项的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | 在 [Array](../) 中搜索指定的项 |
| value | const ValueType\& | 要确定的项索引 |

### ReturnValue

[Index](../../index/) of the first occurrence specified item if the item is found, otherwise -1

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


确定从指定索引开始，数组中指定项第一次出现的索引。

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex)
```


| 参数 | 描述 |
| --- | --- |
| ArrayType | 目标数组中元素的类型 |
| ValueType | 数组中要搜索的项的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | 在 [Array](../) 中搜索指定的项 |
| value | const ValueType\& | 要确定的项索引 |
| startIndex | int | 搜索开始的 [Index](../../index/) |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


确定在由起始索引和范围内元素数量指定的数组项范围中，指定项第一次出现的索引。

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| 参数 | 描述 |
| --- | --- |
| ArrayType | 目标数组中元素的类型 |
| ValueType | 数组中要搜索的项的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | 在 [Array](../) 中搜索指定的项 |
| value | const ValueType\& | 要确定的项索引 |
| startIndex | int | 搜索开始的 [Index](../../index/) |
| count | int | 要搜索的范围内的元素数量 |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
