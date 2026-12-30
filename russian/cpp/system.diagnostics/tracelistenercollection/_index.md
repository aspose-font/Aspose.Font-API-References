---
title: "Класс System::Diagnostics::TraceListenerCollection"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font для C++"
description: "Класс System::Diagnostics::TraceListenerCollection. Предоставляет список объектов TraceListener. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 900
url: /ru/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Предоставляет список объектов [TraceListener](../tracelistener/). Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Методы

| Метод | Описание |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Добавляет слушатель в конец списка. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Добавляет массив слушателей в конец списка. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Добавляет содержимое другой коллекции слушателей в конец списка. |
| [AddRange](./addrange/)(IEnumerablePtr) | Данные RTTI. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Устанавливает слушатель в указанной позиции. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Вставляет слушатель в указанную позицию. |
| [TraceListenerCollection](./tracelistenercollection/)() | Создаёт пустую коллекцию. |
## См. также

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
