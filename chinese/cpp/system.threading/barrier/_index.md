---
title: "System::Threading::Barrier 类"
linktitle: "屏障"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::Barrier 类。启用多个线程在相位边界同步。此类的对象只能在 C++ 中使用 System::MakeObject() 分配。"
type: docs
weight: 200
url: /zh/cpp/system.threading/barrier/
---
## Barrier class


启用多个线程在相位边界同步。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 分配。

```cpp
class Barrier : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | 当前相位的编号（从 0 开始；.NET 使用 64 位值）。 |
| [get_ParticipantCount](./get_participantcount/)() const | 每个相位所需的参与者数量。 |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | 尚未在当前相位到达的参与者。 |
| [SignalAndWait](./signalandwait/)() | 发出到达信号并阻塞，直至所有参与者到达。 |
| [SignalAndWait](./signalandwait/)(int) | 发出到达信号并阻塞，直至所有人到达或超时。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
