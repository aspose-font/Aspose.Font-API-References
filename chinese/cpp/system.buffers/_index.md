---
title: "System::Buffers 命名空间"
linktitle: "System::Buffers"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Buffers 命名空间。"
type: docs
weight: 2800
url: /zh/cpp/system.buffers/
---



## 类

| 类 | 描述 |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | 表示基于堆、以数组为后备的输出接收器，可向其写入数据。 |
| [ArrayPool](./arraypool/) | 提供用于复用托管数组实例的线程安全池（[ArrayPtr<T>](../system/arrayptr/)）。 |
| [BuffersExtensions](./buffersextensions/) | 提供用于处理缓冲区的扩展式辅助方法。 |
| [IBufferWriter](./ibufferwriter/) | 表示用于数据的接收器，消费者可以向其写入数据。此类的对象只能使用 [System::MakeObject()](../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。 |
| [MemoryHandle](./memoryhandle/) | 表示对内存块的句柄。 |
| [MemoryManager](./memorymanager/) | 提供用于管理内存块的抽象。 |
| [ReadOnlySequence](./readonlysequence/) | 表示元素序列，可由单个连续内存块或由连续内存段链表提供支持。 |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | 表示一个链表节点，持有参与多段 [ReadOnlySequence<T>](./readonlysequence/) 的单个连续内存段。 |
| [SearchValues](./searchvalues/) | 提供针对高效搜索优化的不可变只读值集合。值存储在哈希集合中，因此 [Contains()](./searchvalues/contains/) 的平均查找复杂度为 O(1)。 |
| [StandardFormat](./standardformat/) | 表示带可选精度的标准格式说明符。它封装一个格式符号（单个字符，例如 'D'、'X'、'O' 或 '\\0' 表示默认格式）以及范围在 [0, 99] 的可选精度。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../system/smartptr/) 类来管理此类型的对象。 |
## Enums

| 枚举 | 描述 |
| --- | --- |
| [OperationStatus](./operationstatus/) | 表示处理缓冲区的操作的状态。 |
