---
title: "System::Collections::Generic::IReadOnlyList 类"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IReadOnlyList 类。元素只读索引容器的接口。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针在 C++ 中将其作为参数传递给函数。"
type: docs
weight: 3000
url: /zh/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


元素只读索引容器的接口。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针在函数中作为参数传递。

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| 参数 | 描述 |
| --- | --- |
| T | 元素类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | 获取指定索引处的元素。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [BaseType](./basetype/) | RTTI 信息。 |
| [ThisType](./thistype/) | 此类型。 |
| [ValueType](./valuetype/) | 值类型。 |

## 另请参阅

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
