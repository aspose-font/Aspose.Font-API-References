---
title: "System::Threading::Barrier::SignalAndWait Methode"
linktitle: "SignalAndWait"
second_title: "Aspose.Font für C++"
description: "System::Threading::Barrier::SignalAndWait Methode. Signalisiert das Ankommen und blockiert, bis alle Teilnehmer angekommen sind, in C++."
type: docs
weight: 500
url: /de/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Signalisiert das Ankommen und blockiert, bis alle Teilnehmer angekommen sind.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Siehe auch

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Signalisiert das Ankommen und blockiert, bis alle angekommen sind oder die Zeitüberschreitung eintritt.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) in ms oder -1, um unbegrenzt zu warten. |

### ReturnValue

True, wenn die Phase abgeschlossen ist, false bei Timeout. Bei Timeout wird das Ankommen des Aufrufers zurückgerollt.

## Siehe auch

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
