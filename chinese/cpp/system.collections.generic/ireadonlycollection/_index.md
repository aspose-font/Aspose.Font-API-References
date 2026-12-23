---
title: "System::Collections::Generic::IReadOnlyCollection 类"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IReadOnlyCollection 类。元素只读集合的接口。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 函数。"
type: docs
weight: 2800
url: /zh/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


元素只读集合的接口。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装到 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [get_Count](./get_count/)() const | 获取集合中的元素数量。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [ThisType](./thistype/) | 集合类型名称。 |
| [ValueType](./valuetype/) | RTTI 信息。 |

## 另请参阅

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
