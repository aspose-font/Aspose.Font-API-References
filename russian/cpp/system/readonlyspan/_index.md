---
title: "Класс System::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font для C++"
description: "Класс System::ReadOnlySpan. Предназначен для использования внутри класса Span в C++."
type: docs
weight: 6100
url: /ru/cpp/system/readonlyspan/
---
## ReadOnlySpan class


Предназначен для использования внутри класса [Span](../span/).

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Параметр | Описание |
| --- | --- |
| T | Тип элементов в спане. Этот класс предоставляет типобезопасный способ работы с непрерывными последовательностями объектов в режиме только для чтения. Он может использоваться для обёртки массивов, стековых массивов или сырых указателей с сохранением проверки границ. Класс [ReadOnlySpan](./) не владеет памятью, на которую указывает — это лишь представление существующей памяти. |
## Методы

| Метод | Описание |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Создаёт пустой спан только для чтения. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Создает только для чтения span из обычного span. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Создает только для чтения span из строкового литерала. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Преобразует массив в [ReadOnlySpan](./). |
## Примечания


Представляет только для чтения непрерывный регион произвольной памяти.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
