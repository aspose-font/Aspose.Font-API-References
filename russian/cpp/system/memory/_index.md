---
title: "Класс System::Memory"
linktitle: "Memory"
second_title: "Aspose.Font для C++"
description: "Класс System::Memory. Представляет изменяемый сегмент памяти, поддерживаемый массивом, в C++."
type: docs
weight: 5000
url: /ru/cpp/system/memory/
---
## Memory class


Представляет изменяемый сегмент памяти, поддерживаемый массивом.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Методы

| Метод | Описание |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Копирует содержимое этой памяти в целевую память. |
| static [get_Empty](./get_empty/)() | Возвращает пустой экземпляр [Memory](./). |
| [get_Span](./get_span/)() const | Возвращает span, представляющий текущую память. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Неявно преобразует [Memory](./) в [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Создаёт срез текущей памяти. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Создаёт экземпляр [Memory](./) из указанного массива. |
| [ToString](./tostring/)() const | Преобразует память символов в строковое представление. |
| [ToString](./tostring/)() const | Преобразует обычную память в строковое представление. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Пытается скопировать содержимое этой памяти в целевую память. |
## Примечания


Предоставляет span над областью массива и поддерживает создание срезов и копирование.
## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
