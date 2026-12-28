---
title: "System::Buffers::ReadOnlySequence::Slice metod"
linktitle: "Slice"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ReadOnlySequence::Slice metod. Skapar en del av sekvensen som definieras av en start- och slutposition i C++."
type: docs
weight: 1400
url: /sv/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Skapar ett utdrag av sekvensen definierat av en start- och slutposition.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| start | const SequencePosition\& | Positionen för det första elementet i delsekvensen. |
| end | const SequencePosition\& | Positionen en efter det sista elementet i delsekvensen. |

### ReturnValue

Ett [ReadOnlySequence](../) som representerar det begärda delintervallet.

## Se även

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Skapar ett utdrag av sekvensen som börjar vid det angivna offsetet.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| start | int64_t | Förskjutningen för det första elementet i delsekvensen. |

### ReturnValue

Ett [ReadOnlySequence](../) som representerar det begärda delintervallet.

## Se även

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Skapar ett utdrag av sekvensen definierat av en start och längd.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| start | int64_t | Förskjutningen för det första elementet i delsekvensen. |
| längd | int64_t | Antalet element i delsekvensen. |

### ReturnValue

Ett [ReadOnlySequence](../) som representerar det begärda delintervallet.

## Se även

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
