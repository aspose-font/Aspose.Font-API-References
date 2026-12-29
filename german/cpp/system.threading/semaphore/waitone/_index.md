---
title: "System::Threading::Semaphore::WaitOne Methode"
linktitle: "WaitOne"
second_title: "Aspose.Font für C++"
description: "System::Threading::Semaphore::WaitOne Methode. Sperrt das Semaphor. Führt bei Bedarf unbegrenztes Warten in C++ aus."
type: docs
weight: 500
url: /de/cpp/system.threading/semaphore/waitone/
---
## Semaphore::WaitOne() method


Sperrt den Semaphore. Führt bei Bedarf unbegrenztes Warten aus.

```cpp
virtual bool System::Threading::Semaphore::WaitOne() override
```


### ReturnValue

Gibt immer true zurück, da es nicht zurückkehrt, bis das Semaphor gesperrt ist.

## Siehe auch

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Semaphore::WaitOne(int) method


Sperrt den Semaphore. Führt bei Bedarf Warten aus.

```cpp
virtual bool System::Threading::Semaphore::WaitOne(int millisecondsTimeout) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| millisecondsTimeout | int | Wartezeitlimit in Millisekunden. |

### ReturnValue

Gibt true zurück, wenn das Semaphor gesperrt war, oder false, wenn das Zeitlimit überschritten wurde.

## Siehe auch

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
