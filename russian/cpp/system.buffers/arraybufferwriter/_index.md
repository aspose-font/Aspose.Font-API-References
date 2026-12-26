---
title: "System::Buffers::ArrayBufferWriter класс"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font для C++"
description: "System::Buffers::ArrayBufferWriter класс. Представляет собой основанный на куче, массивный выходной приёмник, в который можно записывать данные на C++."
type: docs
weight: 100
url: /ru/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Представляет основанный на куче, массивный выходной приёмник, в который можно записывать данные.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов, хранящихся в writer. |
## Методы

| Метод | Описание |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Уведомляет writer, что **count** объём данных был записан в выходной Span/Memory. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Создаёт экземпляр [ArrayBufferWriter](./), в который можно записывать данные, с начальной ёмкостью по умолчанию. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Создаёт экземпляр [ArrayBufferWriter](./), в который можно записывать данные, с указанной начальной ёмкостью. |
| [Clear](./clear/)() | Очищает данные, записанные в базовый буфер. |
| [get_Capacity](./get_capacity/)() const | Возвращает общее количество места в базовом буфере. |
| [get_FreeCapacity](./get_freecapacity/)() const | Возвращает количество доступного места, в которое ещё можно записывать данные без принудительного увеличения базового буфера. |
| [get_WrittenCount](./get_writtencount/)() const | Возвращает количество данных, записанных в базовый буфер до настоящего момента. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Возвращает данные, записанные в базовый буфер до настоящего момента, в виде [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | Возвращает данные, записанные в базовый буфер до настоящего момента, в виде [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | Возвращает [Memory](../../system/memory/) для записи, который имеет как минимум запрошенную длину (указанную параметром **sizeHint**). Если **sizeHint** не предоставлен (или равен 0), возвращается некоторый непустой буфер. |
| [GetSpan](./getspan/)(int32_t) override | Возвращает [Span](../../system/span/) для записи, который имеет как минимум запрошенную длину (указанную параметром **sizeHint**). Если **sizeHint** не предоставлен (или равен 0), возвращается некоторый непустой буфер. |
| [ResetWrittenCount](./resetwrittencount/)() | Сбрасывает данные, записанные в базовый буфер, без обнуления его содержимого. |

## См. также

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
