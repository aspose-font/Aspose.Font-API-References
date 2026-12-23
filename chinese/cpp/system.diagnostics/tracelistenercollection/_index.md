---
title: "System::Diagnostics::TraceListenerCollection 类"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font 适用于 C++"
description: "System::Diagnostics::TraceListenerCollection 类。提供 TraceListener 对象的列表。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言失败。始终将此类包装在 System::SmartPtr 指针中，并使用该指针将其作为参数传递给 C++ 函数。"
type: docs
weight: 900
url: /zh/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


提供 [TraceListener](../tracelistener/) 对象的列表。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言失败。始终将此类包装在 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | 在列表末尾添加监听器。 |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | 在列表末尾添加监听器数组。 |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | 在列表末尾添加另一个监听器集合的内容。 |
| [AddRange](./addrange/)(IEnumerablePtr) | RTTI 数据。 |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | 在指定位置设置监听器。 |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | 在指定位置插入监听器。 |
| [TraceListenerCollection](./tracelistenercollection/)() | 构造空集合。 |
## 另请参阅

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
