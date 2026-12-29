---
title: "System::Web::HttpResponse класс"
linktitle: "HttpResponse"
second_title: "Aspose.Font для C++"
description: "System::Web::HttpResponse класс. Заглушка, позволяющая связывать переведённый код с ссылками на HttpResponse, но не выполняющую его. Не содержит правильно реализованных членов. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 3000
url: /ru/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Заглушка, позволяющая связывать переведённый код с ссылками на [HttpResponse](./), но не выполняющую его. Не содержит правильно реализованных членов. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Параметр | Описание |
| --- | --- |
| T | Тип элемента. |
## Методы

| Метод | Описание |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Получает элемент по указанному индексу. |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [BaseType](./basetype/) | Информация RTTI. |
| [ThisType](./thistype/) | Текущий тип. |
| [ValueType](./valuetype/) | Тип значения. |

## См. также

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
