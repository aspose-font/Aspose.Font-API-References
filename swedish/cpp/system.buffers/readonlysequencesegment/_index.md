---
title: "System::Buffers::ReadOnlySequenceSegment klass"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ReadOnlySequenceSegment klass. Representerar en länkad listnod som innehåller ett enda sammanhängande minnessegment som deltar i en flersegmentig ReadOnlySequence<T> i C++."
type: docs
weight: 800
url: /sv/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Representerar en länkad listnod som innehåller ett enda sammanhängande minnessegment som deltar i en flersegmentig [ReadOnlySequence<T>](../readonlysequence/).

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element som hålls av segmentet. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Memory](./get_memory/)() const | Hämtar det sammanhängande minnet som hålls av detta segment. |
| [get_Next](./get_next/)() const | Hämtar nästa segment i sekvensen. |
| [get_RunningIndex](./get_runningindex/)() const | Hämtar indexet för det första elementet i detta segment inom hela sekvensen. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Skapar ett tomt segment. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Skapar ett segment som omsluter det angivna minnesblocket. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Ställer in det sammanhängande minnet som hålls av detta segment. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Ställer in nästa segment i sekvensen. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Ställer in indexet för det första elementet i detta segment inom den övergripande sekvensen. |

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
