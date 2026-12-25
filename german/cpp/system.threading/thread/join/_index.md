---
title: "System::Threading::Thread::Join Methode"
linktitle: "Join"
second_title: "Aspose.Font für C++"
description: "System::Threading::Thread::Join Methode. Wartet auf den verwalteten Thread. Führt bei Bedarf unbegrenztes Warten in C++ aus."
type: docs
weight: 1400
url: /de/cpp/system.threading/thread/join/
---
## Thread::Join() method


Tritt dem verwalteten Thread bei. Führt bei Bedarf unbegrenztes Warten aus.

```cpp
void System::Threading::Thread::Join()
```

## Siehe auch

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Thread::Join(int) method


Tritt dem verwalteten Thread bei. Führt begrenztes Warten aus.

```cpp
bool System::Threading::Thread::Join(int millisecondsTimeout)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| millisecondsTimeout | int | Wartezeitlimit in Millisekunden. |

### ReturnValue

True, wenn der Thread erfolgreich beigetreten ist, false, wenn das Zeitlimit überschritten wurde.

## Siehe auch

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Thread::Join(TimeSpan) method


Tritt dem verwalteten Thread bei. Führt begrenztes Warten aus.

```cpp
bool System::Threading::Thread::Join(TimeSpan timeout)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| timeout | TimeSpan | Ein [TimeSpan](../../../system/timespan/) festgelegt auf die Zeitdauer, die gewartet werden soll, bis der Thread beendet ist. |

### ReturnValue

True, wenn der Thread erfolgreich beigetreten ist, false, wenn das Zeitlimit überschritten wurde.

## Siehe auch

* Class [TimeSpan](../../../system/timespan/)
* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
