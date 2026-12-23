---
title: "System::Collections::Generic::StackPtr 类"
linktitle: "StackPtr"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::StackPtr 类。堆栈指针。此类型是用于管理其他对象删除的指针。它应在栈上分配，并以值传递或 const 引用方式传递给 C++ 函数。"
type: docs
weight: 5200
url: /zh/cpp/system.collections.generic/stackptr/
---
## StackPtr class


[Stack](../stack/) pointer. This type is a pointer to manage other object's deletion. It should be allocated on stack and passed to functions either by value or by const reference.

```cpp
template<typename T>class StackPtr : public System::SmartPtr<T0>
```


| 参数 | 描述 |
| --- | --- |
| T | 元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [StackPtr](./stackptr/)() | 构造空指针。 |
| [StackPtr](./stackptr/)(const SharedPtr\<Stack\<T\>\>\&) | 构造引用特定堆栈的指针。 |

## 另请参阅

* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
