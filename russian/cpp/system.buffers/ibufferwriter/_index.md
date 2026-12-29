---
title: "System::Buffers::IBufferWriter класс"
linktitle: "IBufferWriter"
second_title: "Aspose.Font для C++"
description: "Класс System::Buffers::IBufferWriter. Представляет приёмник данных, в который потребитель может записывать данные. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 400
url: /ru/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Представляет приёмник данных, в который потребитель может записывать данные. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Параметр | Описание |
| --- | --- |
| T | Тип элемента, хранящегося в писателе. |
## Методы

| Метод | Описание |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Уведомляет реализацию [IBufferWriter](./) о том, что **count** элементов было записано в вывод. |
| virtual [GetMemory](./getmemory/)(int32_t) | Возвращает [Memory](../../system/memory/), в который можно записывать, и который гарантированно содержит не менее **sizeHint** элементов. |
| virtual [GetSpan](./getspan/)(int32_t) | Возвращает [Span](../../system/span/), в который можно записывать, и который гарантированно содержит не менее **sizeHint** элементов. |

## См. также

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
