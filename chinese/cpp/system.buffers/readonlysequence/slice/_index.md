---
title: "System::Buffers::ReadOnlySequence::Slice 方法"
linktitle: "Slice"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ReadOnlySequence::Slice 方法。创建序列的一个切片，由 C++ 中的起始和结束位置定义。"
type: docs
weight: 1400
url: /zh/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


创建由起始位置和结束位置定义的序列切片。

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 开始 | const SequencePosition\& | 切片的第一个元素的位置。 |
| end | const SequencePosition\& | 切片最后一个元素之后的一个位置。 |

### ReturnValue

一个表示请求的子范围的 [ReadOnlySequence](../)。

## 另请参阅

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


创建从给定偏移量开始的序列切片。

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 开始 | int64_t | 切片第一个元素的偏移量。 |

### ReturnValue

一个表示请求的子范围的 [ReadOnlySequence](../)。

## 另请参阅

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


创建由起始位置和长度定义的序列切片。

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 开始 | int64_t | 切片第一个元素的偏移量。 |
| 长度 | int64_t | 切片中的元素数量。 |

### ReturnValue

一个表示请求的子范围的 [ReadOnlySequence](../)。

## 另请参阅

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
