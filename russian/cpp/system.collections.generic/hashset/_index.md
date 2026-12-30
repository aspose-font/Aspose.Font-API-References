---
title: "System::Collections::Generic::HashSet класс"
linktitle: "HashSet"
second_title: "Aspose.Font для C++"
description: "System::Collections::Generic::HashSet класс. Объявление вперёд класса HashSet в C++."
type: docs
weight: 1800
url: /ru/cpp/system.collections.generic/hashset/
---
## HashSet class


Объявление вперёд класса [HashSet](./).

```cpp
template<typename T>class HashSet : public System::Collections::Generic::BaseSet<T, std::unordered_set<T, EqualityComparerHashAdapter<T>, EqualityComparerAdapter<T>, System::Details::CollectionHelpers::ContainerPointerMode<T>::allocator_type>>
```

## Методы

| Метод | Описание |
| --- | --- |
| [HashSet](./hashset/)() | Информация RTTI. |
| [HashSet](./hashset/)(int) | Создаёт пустой набор с указанной ёмкостью. |
| [HashSet](./hashset/)(const SharedPtr\<IEqualityComparer\<T\>\>\&) | Создаёт пустой набор, использующий указанный компаратор равенства. |
| [HashSet](./hashset/)(const SharedPtr\<IEnumerable\<T\>\>\&) | Создаёт HashSet на основе перечислимых значений. |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [BaseType](./basetype/) | Базовый тип. |
| [ThisPtr](./thisptr/) | Тип указателя. |
| [ThisType](./thistype/) | Тип самого себя. |
## Примечания


Реализация множества на основе хеширования. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

## См. также

* Class [BaseSet](../baseset/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
