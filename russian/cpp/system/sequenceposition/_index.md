---
title: "System::SequencePosition класс"
linktitle: "SequencePosition"
second_title: "Aspose.Font для C++"
description: "System::SequencePosition класс. Представляет позицию элемента в последовательности. Он содержит ссылку на объект сегмента (обычно удерживаемый ReadOnlySequence) и целочисленное смещение внутри этого сегмента. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс System::SmartPtr для управления объектами этого типа в C++."
type: docs
weight: 6300
url: /ru/cpp/system/sequenceposition/
---
## SequencePosition class


Представляет позицию элемента в последовательности. Он содержит ссылку на объект сегмента (обычно удерживаемый ReadOnlySequence) и целочисленное смещение внутри этого сегмента. Этот тип следует выделять в стеке и передавать в функции по значению или по ссылке. Никогда не используйте класс [System::SmartPtr](../smartptr/) для управления объектами этого типа.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Методы

| Метод | Описание |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Определяет, представляют ли текущий [SequencePosition](./) и указанный одинаковую позицию. |
| [GetHashCode](./gethashcode/)() const | Возвращает хеш-код для текущего [SequencePosition](./). |
| [GetInteger](./getinteger/)() const | Получает целочисленное смещение, сопутствующее ссылке на сегмент. |
| [GetObject](./getobject/)() const | Получает ссылку на сегмент, в который указывает эта позиция. |
| [SequencePosition](./sequenceposition/)() | Создаёт объект [SequencePosition](./) по умолчанию, который не ссылается ни на один сегмент. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Создаёт [SequencePosition](./), идентифицирующий указанный ссылочный сегмент. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Создаёт [SequencePosition](./), идентифицирующий указанный ссылочный сегмент и целочисленное смещение внутри этого сегмента. |
## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
