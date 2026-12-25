---
title: "Classe System::Buffers::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::ReadOnlySequence. Rappresenta una sequenza di elementi che può essere supportata sia da un singolo blocco di memoria contiguo sia da una lista collegata di segmenti di memoria contigui in C++."
type: docs
weight: 700
url: /it/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Rappresenta una sequenza di elementi che può essere supportata sia da un singolo blocco di memoria contiguo sia da una lista collegata di segmenti di memoria contigui.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi nella sequenza. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Determina se la sequenza corrente fa riferimento allo stesso intervallo della sequenza specificata. |
| static [get_Empty](./get_empty/)() | Restituisce l'istanza predefinita (vuota) di [ReadOnlySequence](./). |
| [get_End](./get_end/)() const | Restituisce la posizione subito dopo l'ultimo elemento nella sequenza. |
| [get_First](./get_first/)() const | Ottiene il primo blocco di memoria della sequenza. |
| [get_FirstSpan](./get_firstspan/)() const | Ottiene il primo blocco di memoria della sequenza come span di sola lettura. |
| [get_IsEmpty](./get_isempty/)() const | Determina se la sequenza è vuota. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Determina se la sequenza è composta da un unico blocco di memoria contiguo. |
| [get_Length](./get_length/)() const | Ottiene il numero di elementi nella sequenza. |
| [get_Start](./get_start/)() const | Ottiene la posizione del primo elemento nella sequenza. |
| [GetHashCode](./gethashcode/)() const | Restituisce un codice hash per la sequenza corrente. |
| [GetPosition](./getposition/)(int64_t) const | Ottiene la posizione all'offset basato su zero specificato dall'inizio della sequenza. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Ottiene la posizione all'offset basato su zero specificato dalla posizione di origine fornita. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Determina se la sequenza corrente fa riferimento a un intervallo diverso rispetto alla sequenza specificata. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Determina se la sequenza corrente fa riferimento allo stesso intervallo della sequenza specificata. |
| [ReadOnlySequence](./readonlysequence/)() | Crea una [ReadOnlySequence](./) vuota. |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Crea una sequenza a segmento singolo che avvolge la memoria contigua specificata. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Crea una sequenza multi-segmento da un intervallo definito da una posizione di inizio e di fine. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Crea una sequenza multi-segmento da un elenco collegato di segmenti. |
| [Slice](./slice/)(int64_t) const | Crea una porzione della sequenza a partire dall'offset fornito. |
| [Slice](./slice/)(int64_t, int64_t) const | Crea una porzione della sequenza definita da un inizio e una lunghezza. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Crea una porzione della sequenza definita da una posizione di inizio e di fine. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Recupera il blocco di memoria che contiene la posizione fornita. |
## Campi

| Campo | Descrizione |
| --- | --- |
| static [Empty](./empty/) | L'istanza predefinita (vuota) di [ReadOnlySequence](./). |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [value_type](./value_type/) | Il tipo di elemento. |

## Vedi anche

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
