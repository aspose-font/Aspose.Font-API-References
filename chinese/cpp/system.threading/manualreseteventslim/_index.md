---
title: "System::Threading::ManualResetEventSlim 类"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::ManualResetEventSlim 类。轻量级的手动重置事件，在回退到内核等待之前会短暂自旋。此类的对象只能使用 System::MakeObject() 分配。切勿在栈上或通过 operator new 在 C++ 中创建实例。"
type: docs
weight: 1000
url: /zh/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


轻量级的手动重置事件，在回退到内核等待之前会短暂自旋。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 分配。切勿在栈上或通过 operator new 创建实例。

```cpp
class ManualResetEventSlim : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_IsSet](./get_isset/)() const | 如果当前已发信号则为 true。 |
| [get_SpinCount](./get_spincount/)() const | 在回退到内核等待之前使用的自旋计数。 |
| [ManualResetEventSlim](./manualreseteventslim/)() | 默认构造函数：初始为未发信号，使用默认自旋计数。 |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | 将状态重置为未发信号。 |
| [Set](./set/)() | 将状态设为已发信号并释放所有等待者。 |
| [Wait](./wait/)(int) | 阻塞，直到发信号或超时到期。 |
| [Wait](./wait/)() | 无限期阻塞，直到发信号。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
