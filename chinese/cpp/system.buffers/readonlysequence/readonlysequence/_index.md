---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence 构造函数"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence 构造函数。构造一个空的 ReadOnlySequence（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


构造一个空的 [ReadOnlySequence](../)。

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## 另请参阅

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


构造一个单段序列，以包装指定的连续内存。

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 内存 | const ReadOnlyMemory\<T\>\& | 要包装为单段序列的内存块。 |

## 另请参阅

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


根据起始和结束位置定义的范围构造一个多段序列。

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 开始 | const SequencePosition\& | 第一个元素的位置。 |
| end | const SequencePosition\& | 最后一个元素之后的位置。 |

## 另请参阅

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


从段的链表构造一个多段序列。

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | 序列的第一个段。 |
| startIndex | int32_t | 第一个元素在 **startSegment** 内的偏移量。 |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | 序列的最后一个段。 |
| endIndex | int32_t | 最后一个元素之后在 **endSegment** 内的偏移量。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
