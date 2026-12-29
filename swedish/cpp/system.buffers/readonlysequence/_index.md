---
title: "System::Buffers::ReadOnlySequence-klass"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ReadOnlySequence-klass. Representerar en sekvens av element som kan stödjas antingen av ett enda sammanhängande minnesblock eller av en länkad lista av sammanhängande minnessegment i C++."
type: docs
weight: 700
url: /sv/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Representerar en sekvens av element som kan stödjas antingen av ett enda sammanhängande minnesblock eller av en länkad lista med sammanhängande minnessegment.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i sekvensen. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Bestämmer om den aktuella sekvensen refererar till samma intervall som den angivna sekvensen. |
| static [get_Empty](./get_empty/)() | Hämtar standard (tom) [ReadOnlySequence](./) instans. |
| [get_End](./get_end/)() const | Hämtar positionen en efter det sista elementet i sekvensen. |
| [get_First](./get_first/)() const | Hämtar det första minnesblocket i sekvensen. |
| [get_FirstSpan](./get_firstspan/)() const | Hämtar det första minnesblocket i sekvensen som ett skrivskyddat span. |
| [get_IsEmpty](./get_isempty/)() const | Bestämmer om sekvensen är tom. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Bestämmer om sekvensen består av ett enda sammanhängande minnesblock. |
| [get_Length](./get_length/)() const | Hämtar antalet element i sekvensen. |
| [get_Start](./get_start/)() const | Hämtar positionen för det första elementet i sekvensen. |
| [GetHashCode](./gethashcode/)() const | Returnerar en hashkod för den aktuella sekvensen. |
| [GetPosition](./getposition/)(int64_t) const | Hämtar positionen vid det angivna nollbaserade offsetet från sekvensens början. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Hämtar positionen vid det angivna nollbaserade offsetet från den givna ursprungspositionen. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Bestämmer om den aktuella sekvensen refererar till ett annat intervall än den angivna sekvensen. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Bestämmer om den aktuella sekvensen refererar till samma intervall som den angivna sekvensen. |
| [ReadOnlySequence](./readonlysequence/)() | Skapar en tom [ReadOnlySequence](./). |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Skapar en enkelsegmentsekvens som omsluter det angivna sammanhängande minnet. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Skapar en flersegmentsekvens från ett intervall som definieras av en start- och slutposition. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Skapar en flersegmentsekvens från en länkad lista av segment. |
| [Slice](./slice/)(int64_t) const | Skapar ett utdrag av sekvensen som börjar vid det angivna offsetet. |
| [Slice](./slice/)(int64_t, int64_t) const | Skapar ett utdrag av sekvensen definierat av en start och längd. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Skapar ett utdrag av sekvensen definierat av en start- och slutposition. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Hämtar minnesblocket som innehåller den angivna positionen. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [Empty](./empty/) | Standard (tom) [ReadOnlySequence](./)-instans. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [value_type](./value_type/) | Elementtypen. |

## Se även

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
