---
title: "System::Buffers::ReadOnlySequence 类"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ReadOnlySequence 类。表示一个元素序列，该序列可以由单个连续内存块或由连续内存段的链表在 C++ 中提供支持。"
type: docs
weight: 700
url: /zh/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


表示元素序列，可由单个连续内存块或由连续内存段链表提供支持。

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| 参数 | 描述 |
| --- | --- |
| T | 序列中元素的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | 确定当前序列是否引用与指定序列相同的范围。 |
| static [get_Empty](./get_empty/)() | 获取默认（空）[ReadOnlySequence](./) 实例。 |
| [get_End](./get_end/)() const | 获取序列中最后一个元素之后的一个位置。 |
| [get_First](./get_first/)() const | 获取序列的第一个内存块。 |
| [get_FirstSpan](./get_firstspan/)() const | 以只读 span 的形式获取序列的第一个内存块。 |
| [get_IsEmpty](./get_isempty/)() const | 确定序列是否为空。 |
| [get_IsSingleSegment](./get_issinglesegment/)() const | 确定序列是否由单个连续内存块组成。 |
| [get_Length](./get_length/)() const | 获取序列中元素的数量。 |
| [get_Start](./get_start/)() const | 获取序列中第一个元素的位置。 |
| [GetHashCode](./gethashcode/)() const | 返回当前序列的哈希码。 |
| [GetPosition](./getposition/)(int64_t) const | 获取从序列起始位置起指定的零基偏移处的位置。 |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | 获取从给定起始位置起指定的零基偏移处的位置。 |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | 确定当前序列是否引用了与指定序列不同的范围。 |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | 确定当前序列是否引用与指定序列相同的范围。 |
| [ReadOnlySequence](./readonlysequence/)() | 构造一个空的 [ReadOnlySequence](./)。 |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | 构造一个单段序列，以包装指定的连续内存。 |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | 根据起始和结束位置定义的范围构造一个多段序列。 |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | 从段的链表构造一个多段序列。 |
| [Slice](./slice/)(int64_t) const | 创建从给定偏移量开始的序列切片。 |
| [Slice](./slice/)(int64_t, int64_t) const | 创建由起始位置和长度定义的序列切片。 |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | 创建由起始位置和结束位置定义的序列切片。 |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | 检索包含给定位置的内存块。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| static [Empty](./empty/) | 默认（空）[ReadOnlySequence](./) 实例。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [value_type](./value_type/) | 元素类型。 |

## 另请参阅

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
