---
title: "Класс System::Buffers::MemoryManager"
linktitle: "MemoryManager"
second_title: "Aspose.Font для C++"
description: "Класс System::Buffers::MemoryManager. Предоставляет абстракцию для управления блоками памяти в C++."
type: docs
weight: 600
url: /ru/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Предоставляет абстракцию для управления блоками памяти.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в памяти. |
## Методы

| Метод | Описание |
| --- | --- |
| [Dispose](./dispose/)() override | Освобождает менеджер памяти и освобождает все удерживаемые им ресурсы. |
| virtual [get_Memory](./get_memory/)() | Возвращает [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | Возвращает span, оборачивающий базовую память. |
| virtual [Pin](./pin/)(int32_t) | Возвращает дескриптор памяти, который был закреплён, чтобы можно было получить его адрес. |
| virtual [Unpin](./unpin/)() | Указывает, что память может быть перемещена снова; освобождает ранее закреплённую память. |

## См. также

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
