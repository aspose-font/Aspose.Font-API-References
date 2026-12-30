---
title: "Класс System::Buffers::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font для C++"
description: "Класс System::Buffers::ReadOnlySequence. Представляет последовательность элементов, которая может быть основана либо на едином непрерывном блоке памяти, либо на связанном списке непрерывных сегментов памяти в C++."
type: docs
weight: 700
url: /ru/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Представляет последовательность элементов, которая может быть основана либо на едином непрерывном блоке памяти, либо на связанном списке непрерывных сегментов памяти.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в последовательности. |
## Методы

| Метод | Описание |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Определяет, ссылается ли текущая последовательность на тот же диапазон, что и указанная последовательность. |
| static [get_Empty](./get_empty/)() | Получает экземпляр по умолчанию (пустой) [ReadOnlySequence](./). |
| [get_End](./get_end/)() const | Получает позицию, следующую за последним элементом в последовательности. |
| [get_First](./get_first/)() const | Получает первый блок памяти последовательности. |
| [get_FirstSpan](./get_firstspan/)() const | Получает первый блок памяти последовательности в виде только для чтения span. |
| [get_IsEmpty](./get_isempty/)() const | Определяет, пустая ли последовательность. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Определяет, состоит ли последовательность из одного непрерывного блока памяти. |
| [get_Length](./get_length/)() const | Получает количество элементов в последовательности. |
| [get_Start](./get_start/)() const | Получает позицию первого элемента в последовательности. |
| [GetHashCode](./gethashcode/)() const | Возвращает хеш-код текущей последовательности. |
| [GetPosition](./getposition/)(int64_t) const | Получает позицию по заданному нулевому смещению от начала последовательности. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Получает позицию по заданному нулевому смещению от указанной исходной позиции. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Определяет, ссылается ли текущая последовательность на другой диапазон, чем указанная последовательность. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Определяет, ссылается ли текущая последовательность на тот же диапазон, что и указанная последовательность. |
| [ReadOnlySequence](./readonlysequence/)() | Создаёт пустой [ReadOnlySequence](./). |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Создаёт одно‑сегментную последовательность, оборачивающую указанную непрерывную память. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Создаёт многосегментную последовательность из диапазона, определённого начальной и конечной позицией. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Создаёт многосегментную последовательность из связного списка сегментов. |
| [Slice](./slice/)(int64_t) const | Создаёт срез последовательности, начинающийся с заданного смещения. |
| [Slice](./slice/)(int64_t, int64_t) const | Создаёт срез последовательности, определённый началом и длиной. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Создаёт срез последовательности, определённый начальной и конечной позицией. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Получает блок памяти, содержащий заданную позицию. |
## Поля

| Поле | Описание |
| --- | --- |
| static [Empty](./empty/) | Экземпляр [ReadOnlySequence](./) по умолчанию (пустой). |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [value_type](./value_type/) | Тип элемента. |

## См. также

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
