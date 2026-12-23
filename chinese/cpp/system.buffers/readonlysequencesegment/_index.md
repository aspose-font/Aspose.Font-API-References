---
title: "System::Buffers::ReadOnlySequenceSegment 类"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ReadOnlySequenceSegment 类。表示一个链表节点，持有单个连续内存段，参与 C++ 中的多段 ReadOnlySequence<T>。"
type: docs
weight: 800
url: /zh/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


表示一个链表节点，持有单个连续内存段，参与多段 [ReadOnlySequence<T>](../readonlysequence/)。

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| 参数 | 描述 |
| --- | --- |
| T | 段中持有的元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [get_Memory](./get_memory/)() const | 获取此段持有的连续内存。 |
| [get_Next](./get_next/)() const | 获取序列中的下一个段。 |
| [get_RunningIndex](./get_runningindex/)() const | 获取此段在整体序列中第一个元素的索引。 |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | 构造一个空段。 |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | 构造一个包装给定内存块的段。 |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | 设置此段持有的连续内存。 |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | 设置序列中的下一个段。 |
| [set_RunningIndex](./set_runningindex/)(int64_t) | 设置此段在整体序列中第一个元素的索引。 |

## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
