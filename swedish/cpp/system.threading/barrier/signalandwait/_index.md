---
title: "System::Threading::Barrier::SignalAndWait metod"
linktitle: "SignalAndWait"
second_title: "Aspose.Font för C++"
description: "System::Threading::Barrier::SignalAndWait metod. Signalerar ankomst och blockerar tills alla deltagare har anlänt i C++."
type: docs
weight: 500
url: /sv/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Signaliserar ankomst och blockerar tills alla deltagare har anlänt.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Se även

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Signaliserar ankomst och blockerar tills alla har anlänt eller tidsgränsen löper ut.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) i ms, eller -1 för att vänta för alltid. |

### ReturnValue

True om fasen slutfördes, false vid timeout. Vid timeout återkallas anroparens ankomst.

## Se även

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
