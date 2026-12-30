---
title: "System::Threading::CountdownEvent Klasse"
linktitle: "CountdownEvent"
second_title: "Aspose.Font für C++"
description: "System::Threading::CountdownEvent Klasse. Blockiert wartende Threads, bis die Zählung null erreicht. Objekte dieser Klasse sollten nur mit System::MakeObject() in C++ alloziert werden."
type: docs
weight: 600
url: /de/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Blockiert wartende Threads, bis die Zählung null erreicht. Objekte dieser Klasse sollten nur mit [System::MakeObject()](../../system/makeobject/) alloziert werden.

```cpp
class CountdownEvent : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [AddCount](./addcount/)() | Erhöht die Zählung; nicht erlaubt, solange die Zählung null ist. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Aktuelle Zählung. |
| [get_InitialCount](./get_initialcount/)() const | Anfangszählung, die beim Erzeugen angegeben wird. |
| [get_IsSet](./get_isset/)() const | Wahr, wenn die Zählung null ist. |
| [Reset](./reset/)() | Setzt die Zählung auf initialCount zurück. Nicht erlaubt, solange wartende Threads existieren. |
| [Signal](./signal/)() | Verringert die Zählung; setzt das interne Ereignis, wenn sie 0 erreicht. Wirft System::InvalidOperationException, wenn sie bereits null ist. |
| [SignalAndCheck](./signalandcheck/)() | Signalisiert und gibt true zurück, wenn die Zählung null wird. |
| [Wait](./wait/)(int) | Blockiert, bis die Zählung null erreicht oder das Zeitlimit abläuft. |
| [Wait](./wait/)() | Blockiert unbegrenzt, bis die Zählung null erreicht. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
