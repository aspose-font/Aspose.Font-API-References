---
title: "System::Threading::CountdownEvent class"
linktitle: "CountdownEvent"
second_title: "Aspose.Font för C++"
description: "System::Threading::CountdownEvent class. Blockerar väntare tills dess räknare når noll. Objekt av denna klass bör endast allokeras med System::MakeObject() i C++."
type: docs
weight: 600
url: /sv/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Blockerar väntare tills dess räknare når noll. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddCount](./addcount/)() | Ökar räknaren; tillåts inte medan räknaren är noll. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Aktuell räknare. |
| [get_InitialCount](./get_initialcount/)() const | Initial räknare som anges vid konstruktion. |
| [get_IsSet](./get_isset/)() const | Sant om räknaren är noll. |
| [Reset](./reset/)() | Återställer räknaren till initialCount. Tillåts inte medan väntare finns. |
| [Signal](./signal/)() | Minskar räknaren; sätter det interna händelseobjektet när den når 0. Kastar System::InvalidOperationException om den redan är noll. |
| [SignalAndCheck](./signalandcheck/)() | Signaliserar och, om räknaren blir noll, returnerar sant. |
| [Wait](./wait/)(int) | Blockerar tills räknaren når noll eller tidsgränsen löper ut. |
| [Wait](./wait/)() | Blockerar på obestämd tid tills räknaren når noll. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
