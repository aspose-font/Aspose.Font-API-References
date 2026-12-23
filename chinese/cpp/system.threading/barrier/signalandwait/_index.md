---
title: "System::Threading::Barrier::SignalAndWait 方法"
linktitle: "SignalAndWait"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::Barrier::SignalAndWait 方法。发出到达信号并阻塞，直至所有参与者到达（在 C++ 中）。"
type: docs
weight: 500
url: /zh/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


发出到达信号并阻塞，直至所有参与者到达。

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## 另请参阅

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


发出到达信号并阻塞，直至所有人到达或超时。

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/)（毫秒），或 -1 表示永久等待。 |

### ReturnValue

如果阶段完成则返回 true，超时则返回 false。超时时，调用者的到达会被回滚。

## 另请参阅

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
