---
title: "System::Buffers::ReadOnlySequence::TryGet-Methode"
linktitle: "TryGet"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ReadOnlySequence::TryGet-Methode. Ruft den Speicherblock ab, der die angegebene Position in C++ enthält."
type: docs
weight: 1500
url: /de/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


Ruft den Speicherblock ab, der die angegebene Position enthält.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Position | SequencePosition\& | Bei Eingabe eine Position, die ein Segment identifiziert. Bei Ausgabe wird sie auf die Position des ersten Elements des nächsten Segments aktualisiert (wenn **advance** true ist), oder andernfalls am Ende des zurückgegebenen Speichers belassen. |
| Speicher | ReadOnlyMemory\<T\>\& | Wenn diese Methode zurückkehrt, enthält sie den Speicherblock, der an der angegebenen Position beginnt. |
| advance | bool | True, um die Position nach dem Lesen auf das nächste Segment vorzurücken. |

### ReturnValue

True, wenn ein Segment gefunden wurde und **memory** gefüllt wurde; andernfalls false.

## Siehe auch

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
