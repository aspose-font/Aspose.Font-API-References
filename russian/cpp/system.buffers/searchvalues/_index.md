---
title: "System::Buffers::SearchValues класс"
linktitle: "SearchValues"
second_title: "Aspose.Font для C++"
description: "System::Buffers::SearchValues class. Предоставляет неизменяемый, только для чтения набор значений, оптимизированный для эффективного поиска. Значения хранятся в хеш‑множестве, поэтому Contains() выполняет поиск со средней сложностью O(1) в C++."
type: docs
weight: 900
url: /ru/cpp/system.buffers/searchvalues/
---
## SearchValues class


Предоставляет неизменяемый, только для чтения набор значений, оптимизированный для эффективного поиска. Значения хранятся в хеш‑множестве, поэтому [Contains()](./contains/) выполняет поиск со средней сложностью O(1).

```cpp
template<typename T>class SearchValues : public System::Object
```


| Параметр | Описание |
| --- | --- |
| T | Тип значений для поиска. |
## Методы

| Метод | Описание |
| --- | --- |
| [Contains](./contains/)(T) const | Определяет, содержится ли указанное значение в наборе. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Создаёт экземпляр [SearchValues](./) из указанного набора значений. |
| [SearchValues](./searchvalues/)() | Создаёт пустой экземпляр [SearchValues](./). |

## См. также

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
