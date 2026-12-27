---
title: "System::Threading::Barrier::SignalAndWait método"
linktitle: "SignalAndWait"
second_title: "Aspose.Font para C++"
description: "System::Threading::Barrier::SignalAndWait método. Señala la llegada y bloquea hasta que todos los participantes lleguen en C++."
type: docs
weight: 500
url: /es/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Señala la llegada y bloquea hasta que todos los participantes lleguen.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Ver también

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Señala la llegada y bloquea hasta que todos lleguen o expire el tiempo de espera.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) en ms, o -1 para esperar indefinidamente. |

### ReturnValue

True si la fase se completó, false en caso de tiempo de espera. En caso de tiempo de espera, la llegada del llamador se revierte.

## Ver también

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
