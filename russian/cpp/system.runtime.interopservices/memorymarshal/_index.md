---
title: "System::Runtime::InteropServices::MemoryMarshal класс"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font для C++"
description: "System::Runtime::InteropServices::MemoryMarshal класс. Предоставляет реализацию маршалинга памяти. Только для совместимости с переведённым кодом, поскольку управляемый код не поддерживается на стороне C++. Это статический тип без сервисов экземпляра. Ни при каких обстоятельствах не следует создавать его экземпляры в C++."
type: docs
weight: 200
url: /ru/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Предоставляет реализацию маршалинга памяти. Только для совместимости с транслированным кодом, так как управляемый код не поддерживается на стороне C++. Это статический тип без сервисов экземпляра. Вы никогда не должны создавать его экземпляры каким-либо способом.

```cpp
class MemoryMarshal
```

## Методы

| Метод | Описание |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Преобразует [Span](../../system/span/) одного примитивного типа T в [Span](../../system/span/) байтов. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Преобразует [ReadOnlyMemory](../../system/readonlymemory/) в изменяемый [Memory](../../system/memory/). |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Преобразует [Span](../../system/span/) одного примитивного типа TFrom в другой примитивный тип TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Получает ссылку на первый элемент указанного span. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Получает ссылку на первый элемент указанного span только для чтения. |
## См. также

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
