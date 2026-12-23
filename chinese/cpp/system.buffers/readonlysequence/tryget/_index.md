---
title: "System::Buffers::ReadOnlySequence::TryGet 方法"
linktitle: "TryGet"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::ReadOnlySequence::TryGet 方法。检索包含给定位置的内存块（C++）。"
type: docs
weight: 1500
url: /zh/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


检索包含给定位置的内存块。

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 位置 | SequencePosition\& | 在输入时，位置标识一个段。 在输出时，更新为下一个段的第一个元素的位置（如果 **advance** 为 true），否则保持在返回的内存末尾。 |
| 内存 | ReadOnlyMemory\<T\>\& | 当此方法返回时，包含从给定位置开始的内存块。 |
| 前进 | bool | True 表示在读取后将位置前进到下一个段。 |

### ReturnValue

如果找到段并且已填充 **memory**，则为 True；否则为 false。

## 另请参阅

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
