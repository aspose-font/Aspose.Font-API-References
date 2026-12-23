---
title: "System::Buffers::IBufferWriter 类"
linktitle: "IBufferWriter"
second_title: "Aspose.Font 适用于 C++"
description: "System::Buffers::IBufferWriter 类。表示数据的接收端，消费者可以向其写入数据。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 中的函数。"
type: docs
weight: 400
url: /zh/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


表示数据的接收端，消费者可以向其写入数据。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| 参数 | 描述 |
| --- | --- |
| T | 写入器持有的元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | 通知 [IBufferWriter](./) 实现已向输出写入 **count** 个元素。 |
| virtual [GetMemory](./getmemory/)(int32_t) | 返回一个可写入的 [Memory](../../system/memory/)，并保证至少包含 **sizeHint** 个元素。 |
| virtual [GetSpan](./getspan/)(int32_t) | 返回一个可写入的 [Span](../../system/span/)，并保证至少包含 **sizeHint** 个元素。 |

## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
