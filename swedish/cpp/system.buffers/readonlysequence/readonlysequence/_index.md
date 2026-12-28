---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence konstruktor"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence konstruktor. Skapar en tom ReadOnlySequence i C++."
type: docs
weight: 100
url: /sv/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Skapar en tom [ReadOnlySequence](../).

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Se även

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Skapar en enkelsegmentsekvens som omsluter det angivna sammanhängande minnet.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| minne | const ReadOnlyMemory\<T\>\& | Minneblocken som ska omslutas som en enkelsegmentsekvens. |

## Se även

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Skapar en flersegmentsekvens från ett intervall som definieras av en start- och slutposition.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| start | const SequencePosition\& | Positionen för det första elementet. |
| end | const SequencePosition\& | Positionen en efter det sista elementet. |

## Se även

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Skapar en flersegmentsekvens från en länkad lista av segment.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Det första segmentet i sekvensen. |
| startIndex | int32_t | Förskjutningen för det första elementet inom **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Det sista segmentet i sekvensen. |
| endIndex | int32_t | Förskjutningen en efter det sista elementet inom **endSegment**. |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
