---
title: "Класс System::Text::Json::JsonMemoryMarshal"
linktitle: "JsonMemoryMarshal"
second_title: "Aspose.Font для C++"
description: "Класс System::Text::Json::JsonMemoryMarshal. Помощники маршалинга байтовых спанов, используемые реализацией JSON‑чтения/записи в C++."
type: docs
weight: 1100
url: /ru/cpp/system.text.json/jsonmemorymarshal/
---
## JsonMemoryMarshal class


Вспомогательные функции маршаллинга байтовых диапазонов, используемые реализацией JSON‑чтения/записи.

```cpp
class JsonMemoryMarshal
```

## Методы

| Метод | Описание |
| --- | --- |
| static [Cast](./cast/)(const ReadOnlySpan\<TFrom\>\&) | Преобразует только‑для‑чтения спан одного примитивного типа TFrom в другой примитивный тип TTo. |
| static [Read](./read/)(const ReadOnlySpan\<uint8_t\>\&) | Считывает значение типа T с начала указанного байтового спана. |
| static [Read](./read/)(const Span\<uint8_t\>\&) | Считывает значение типа T с начала указанного байтового спана. |
| static [Write](./write/)(const Span\<uint8_t\>\&, T\&) | Записывает значение типа T в начало указанного диапазона байтов. |
## См. также

* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
