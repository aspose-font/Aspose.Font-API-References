---
title: "Класс System::Collections::IComparer"
linktitle: "IComparer"
second_title: "Aspose.Font для C++"
description: "Класс System::Collections::IComparer. Интерфейс, сравнивающий два объекта по принципу больше‑равно‑меньше. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи в функции в качестве аргумента в C++."
type: docs
weight: 500
url: /ru/cpp/system.collections/icomparer/
---
## IComparer class


Интерфейс, сравнивающий два объекта по принципу больше‑равно‑меньше. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи в функции в качестве аргумента.

```cpp
class IComparer : public virtual System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [Compare](./compare/)(const SharedPtr\<Object\>\&, const SharedPtr\<Object\>\&) const | Информация RTTI. |

## См. также

* Class [Object](../../system/object/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
