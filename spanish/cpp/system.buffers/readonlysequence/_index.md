---
title: "Clase System::Buffers::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::ReadOnlySequence. Representa una secuencia de elementos que puede estar respaldada ya sea por un único bloque de memoria contiguo o por una lista enlazada de segmentos de memoria contiguos en C++."
type: docs
weight: 700
url: /es/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Representa una secuencia de elementos que puede estar respaldada ya sea por un único bloque de memoria contiguo o por una lista enlazada de segmentos de memoria contiguos.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos en la secuencia. |
## Métodos

| Método | Descripción |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Determina si la secuencia actual referencia el mismo rango que la secuencia especificada. |
| static [get_Empty](./get_empty/)() | Obtiene la instancia predeterminada (vacía) de [ReadOnlySequence](./). |
| [get_End](./get_end/)() const | Obtiene la posición un elemento después del último elemento en la secuencia. |
| [get_First](./get_first/)() const | Obtiene el primer bloque de memoria de la secuencia. |
| [get_FirstSpan](./get_firstspan/)() const | Obtiene el primer bloque de memoria de la secuencia como un span de solo lectura. |
| [get_IsEmpty](./get_isempty/)() const | Determina si la secuencia está vacía. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Determina si la secuencia consta de un solo bloque de memoria contiguo. |
| [get_Length](./get_length/)() const | Obtiene el número de elementos en la secuencia. |
| [get_Start](./get_start/)() const | Obtiene la posición del primer elemento en la secuencia. |
| [GetHashCode](./gethashcode/)() const | Devuelve un código hash para la secuencia actual. |
| [GetPosition](./getposition/)(int64_t) const | Obtiene la posición en el desplazamiento especificado basado en cero desde el inicio de la secuencia. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Obtiene la posición en el desplazamiento especificado basado en cero desde la posición de origen dada. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Determina si la secuencia actual hace referencia a un rango diferente al de la secuencia especificada. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Determina si la secuencia actual referencia el mismo rango que la secuencia especificada. |
| [ReadOnlySequence](./readonlysequence/)() | Construye una [ReadOnlySequence](./) vacía. |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Construye una secuencia de un solo segmento que envuelve la memoria contigua especificada. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Construye una secuencia de varios segmentos a partir de un rango definido por una posición de inicio y fin. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Construye una secuencia de varios segmentos a partir de una lista enlazada de segmentos. |
| [Slice](./slice/)(int64_t) const | Crea una porción de la secuencia que comienza en el desplazamiento dado. |
| [Slice](./slice/)(int64_t, int64_t) const | Crea una porción de la secuencia definida por un inicio y una longitud. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Crea una porción de la secuencia definida por una posición de inicio y fin. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Recupera el bloque de memoria que contiene la posición dada. |
## Campos

| Campo | Descripción |
| --- | --- |
| static [Empty](./empty/) | La instancia predeterminada (vacía) de [ReadOnlySequence](./). |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [value_type](./value_type/) | El tipo de elemento. |

## Ver también

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
