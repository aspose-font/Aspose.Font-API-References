---
title: "System::Range класс"
linktitle: "Range"
second_title: "Aspose.Font для C++"
description: "System::Range класс. Представляет диапазон с начальным и конечным индексом. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс System::SmartPtr для управления объектами этого типа в C++."
type: docs
weight: 5900
url: /ru/cpp/system/range/
---
## Range class


Представляет диапазон с начальным и конечным индексом. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс [System::SmartPtr](../smartptr/) для управления объектами этого типа.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## Методы

| Метод | Описание |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | Создаёт диапазон, начинающийся с начала коллекции и заканчивающийся указанным конечным индексом. |
| [Equals](./equals/)(const Range\&) const | Определяет, равен ли текущий диапазон указанному диапазону. |
| static [get_All](./get_all/)() | Возвращает [Range](./), представляющий всю коллекцию. |
| [get_End](./get_end/)() const | Получает индекс End. |
| [get_Start](./get_start/)() const | Получает индекс Start. |
| [GetHashCode](./gethashcode/)() const | Возвращает хеш-код для текущего диапазона. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | Вычисляет нулевое смещение начала и длину для указанной длины коллекции. |
| [Range](./range/)() | Создаёт пустой диапазон. |
| [Range](./range/)(const Index\&, const Index\&) | Создаёт [Range](./) из указанных индексов start и end. |
| static [StartAt](./startat/)(const Index\&) | Создаёт диапазон, начинающийся с указанного индекса start и продолжающийся до конца коллекции. |
## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
