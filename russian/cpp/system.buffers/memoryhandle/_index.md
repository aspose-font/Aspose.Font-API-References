---
title: "Класс System::Buffers::MemoryHandle"
linktitle: "MemoryHandle"
second_title: "Aspose.Font для C++"
description: "Класс System::Buffers::MemoryHandle. Представляет дескриптор блока памяти в C++."
type: docs
weight: 500
url: /ru/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Представляет дескриптор блока памяти.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Методы

| Метод | Описание |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Освобождает ресурсы, удерживаемые дескриптором памяти. |
| [get_Pointer](./get_pointer/)() const | Получает необработанный указатель памяти, связанный с этим дескриптором. |
| [MemoryHandle](./memoryhandle/)(void *) | Инициализирует новый экземпляр типа [MemoryHandle](./). |
## Примечания


Этот тип‑значение оборачивает необработанный указатель памяти и предоставляет абстракцию освобождаемого дескриптора. Он используется для представления владения областью памяти в API, связанных с буферами. Фактическое управление памятью (выделение и освобождение) этим типом не выполняется. Все объекты в C++ неперемещаемы, поэтому он просто хранит указатель на блок памяти.
## См. также

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
