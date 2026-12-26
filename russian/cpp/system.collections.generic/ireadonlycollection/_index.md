---
title: "System::Collections::Generic::IReadOnlyCollection класс"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font для C++"
description: "System::Collections::Generic::IReadOnlyCollection класс. Интерфейс только для чтения коллекции элементов. Объекты этого класса должны выделяться только с помощью функции System::MakeObject() . Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 2800
url: /ru/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Интерфейс только для чтения коллекции элементов. Объекты этого класса должны выделяться только с помощью функции [System::MakeObject()](../../system/makeobject/) . Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Получает количество элементов в коллекции. |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [ThisType](./thistype/) | Имя типа коллекции. |
| [ValueType](./valuetype/) | Информация RTTI. |

## См. также

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
