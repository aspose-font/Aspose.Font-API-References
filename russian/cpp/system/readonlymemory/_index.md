---
title: "Класс System::ReadOnlyMemory"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font для C++"
description: "Класс System::ReadOnlyMemory. Представляет сегмент только для чтения памяти, поддерживаемый массивом в C++."
type: docs
weight: 6000
url: /ru/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Представляет сегмент памяти только для чтения, поддерживаемый массивом.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Методы

| Метод | Описание |
| --- | --- |
| static [get_Empty](./get_empty/)() | Получает пустой экземпляр [ReadOnlyMemory](./). |
| [get_Span](./get_span/)() const | Получает только для чтения span, представляющий текущую память. |
| [Slice](./slice/)(int32_t, int32_t) const | Создаёт срез текущей памяти только для чтения. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Создаёт экземпляр [ReadOnlyMemory](./) из указанного массива. |
| [ToString](./tostring/)() const | Преобразует память только для чтения символов в строковое представление. |
| [ToString](./tostring/)() const | Преобразует обычную память только для чтения в строковое представление. |
## Примечания


Предоставляет только для чтения span над областью массива и поддерживает срезы.
## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
