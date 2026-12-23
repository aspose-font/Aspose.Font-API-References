---
title: "System::Threading::CountdownEvent class"
linktitle: "CountdownEvent"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::CountdownEvent class。阻塞等待者，直到其计数达到零。此类的对象应仅使用 C++ 中的 System::MakeObject() 分配。"
type: docs
weight: 600
url: /zh/cpp/system.threading/countdownevent/
---
## CountdownEvent class


阻塞等待者，直到其计数达到零。此类的对象应仅使用 [System::MakeObject()](../../system/makeobject/) 分配。

```cpp
class CountdownEvent : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [AddCount](./addcount/)() | 递增计数；当计数为零时不允许。 |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | 当前计数。 |
| [get_InitialCount](./get_initialcount/)() const | 构造时提供的初始计数。 |
| [get_IsSet](./get_isset/)() const | 如果计数为零则为 true。 |
| [Reset](./reset/)() | 将计数重置为 initialCount。当存在等待者时不允许。 |
| [Signal](./signal/)() | 递减计数；当计数降至 0 时设置内部事件。如果已经为零则抛出 System::InvalidOperationException。 |
| [SignalAndCheck](./signalandcheck/)() | 发信，并且如果计数变为零，返回 true。 |
| [Wait](./wait/)(int) | 阻塞，直到计数达到零或超时到期。 |
| [Wait](./wait/)() | 无限期阻塞，直到计数达到零。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
