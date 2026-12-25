---
title: "System::Threading::ManualResetEventSlim Klasse"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font für C++"
description: "System::Threading::ManualResetEventSlim Klasse. Ein leichtgewichtiges Manual-Reset-Ereignis, das kurzzeitig spint, bevor es auf Kernel-Warten zurückfällt. Objekte dieser Klasse sollten nur mit System::MakeObject() alloziert werden. Erstellen Sie niemals Instanzen auf dem Stack oder über operator new in C++."
type: docs
weight: 1000
url: /de/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Ein leichtgewichtiges Manual-Reset-Ereignis, das kurzzeitig spint, bevor es auf Kernel-Warten zurückfällt. Objekte dieser Klasse sollten nur mit [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals Instanzen auf dem Stack oder über operator new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Wahr, wenn derzeit signalisiert. |
| [get_SpinCount](./get_spincount/)() const | Spin-Anzahl, die verwendet wird, bevor auf Kernel-Warten zurückgegriffen wird. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Standardkonstruktor: zunächst nicht signalisiert, Standard-Spin-Anzahl. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Setzt den Zustand auf nicht signalisiert zurück. |
| [Set](./set/)() | Setzt den Zustand auf signalisiert und gibt alle Wartenden frei. |
| [Wait](./wait/)(int) | Blockiert, bis signalisiert wird oder das Timeout abläuft. |
| [Wait](./wait/)() | Blockiert unbegrenzt, bis signalisiert wird. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
