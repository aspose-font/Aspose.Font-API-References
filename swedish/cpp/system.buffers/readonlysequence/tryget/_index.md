---
title: "System::Buffers::ReadOnlySequence::TryGet metod"
linktitle: "TryGet"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ReadOnlySequence::TryGet method. Hämtar minnesblocket som innehåller den angivna positionen i C++."
type: docs
weight: 1500
url: /sv/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Hämtar minnesblocket som innehåller den angivna positionen.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| position | SequencePosition\& | Vid inmatning, en position som identifierar ett segment. Vid utmatning uppdateras den till positionen för det första elementet i nästa segment (om **advance** är sant), eller lämnas kvar i slutet av det returnerade minnet annars. |
| minne | ReadOnlyMemory\<T\>\& | När den här metoden returnerar innehåller den minnesblocket som börjar vid den angivna positionen. |
| advance | bool | Sant för att flytta positionen till nästa segment efter läsning. |

### ReturnValue

Sant om ett segment hittades och **memory** fylldes; annars falskt.

## Se även

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
