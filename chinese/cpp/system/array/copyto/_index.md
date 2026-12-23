---
title: "System::Array::CopyTo 方法"
linktitle: "CopyTo"
second_title: "Aspose.Font 适用于 C++"
description: "System::Array::CopyTo 方法。将当前数组的所有元素复制到指定的目标数组。元素在 C++ 中从由 arrayIndex 参数指定的索引开始插入到目标数组中。"
type: docs
weight: 900
url: /zh/cpp/system/array/copyto/
---
## Array::CopyTo(ArrayPtr\<T\>, int) method


复制当前数组的所有元素到指定的目标数组。元素被插入到目标数组中，从 arrayIndex 参数指定的索引开始。

```cpp
virtual void System::Array<T>::CopyTo(ArrayPtr<T> arr, int arrayIndex) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arr | ArrayPtr\<T\> | 目标数组 |
| arrayIndex | int | [Index](../../index/) 在目标数组中，指定开始插入复制项目的位置 |

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t) const method


复制当前数组的所有元素到指定的目标数组。元素被插入到目标数组中，从 dstIndex 参数指定的索引开始。

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t dstIndex) const
```


| 参数 | 描述 |
| --- | --- |
| DstType | 目标数组中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | 目标数组 |
| dstIndex | int64_t | [Index](../../index/) 在目标数组中，指定开始插入复制项目的位置 |

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t, int64_t, int64_t) const method


复制指定数量的元素从当前数组在指定位置开始，到指定的目标数组。元素被插入到目标数组中，从 dstIndex 参数指定的索引开始。

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| 参数 | 描述 |
| --- | --- |
| DstType | 目标数组中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | 目标数组 |
| srcIndex | int64_t | [Index](../../index/) 在源数组中，指定开始复制项目的位置 |
| dstIndex | int64_t | [Index](../../index/) 在目标数组中，指定开始插入复制项目的位置 |
| count | int64_t | 要复制的元素数量 |

## 另请参阅

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t) const method


复制当前数组的所有元素到指定的目标数组视图。元素被插入到目标数组视图中，从 dstIndex 参数指定的索引开始。

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t dstIndex) const
```


| 参数 | 描述 |
| --- | --- |
| DstType | 目标数组视图中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | 目标数组视图 |
| dstIndex | int64_t | [Index](../../index/) 在目标数组视图中，指定开始插入复制项目的位置 |

## 另请参阅

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t, int64_t, int64_t) const method


复制指定数量的元素从当前数组在指定位置开始，到指定的目标数组视图。元素被插入到目标数组视图中，从 dstIndex 参数指定的索引开始。

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| 参数 | 描述 |
| --- | --- |
| DstType | 目标数组视图中元素的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | 目标数组视图 |
| srcIndex | int64_t | [Index](../../index/) 在源数组中，指定开始复制项目的位置 |
| dstIndex | int64_t | [Index](../../index/) 在目标数组视图中，指定开始插入复制项目的位置 |
| count | int64_t | 要复制的元素数量 |

## 另请参阅

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
