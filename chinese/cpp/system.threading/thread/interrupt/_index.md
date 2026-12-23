---
title: "System::Threading::Thread::Interrupt 方法"
linktitle: "Interrupt"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::Thread::Interrupt 方法。中断处于 WaitSleepJoin 状态的线程。如果线程当前处于 Running 状态，interrupt 将被记录为挂起，并在下次调用 Sleep() 时交付。对尚未启动或已停止的线程没有影响。该行为在 C++ 中与 .NET 对 Running 情况的行为相匹配。"
type: docs
weight: 1300
url: /zh/cpp/system.threading/thread/interrupt/
---
## Thread::Interrupt method


中断处于 WaitSleepJoin 状态的线程。如果线程当前处于 Running 状态，中断会被记录为挂起，并将在下一个 [Sleep()](../sleep/) 调用时递送。对尚未启动或已停止的线程没有影响。匹配 .NET 在 Running 情况下的行为。

```cpp
void System::Threading::Thread::Interrupt()
```

## 另请参阅

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
