---
title: "Класс System::Reflection::ParameterInfo"
linktitle: "ParameterInfo"
second_title: "Aspose.Font для C++"
description: "Класс System::Reflection::ParameterInfo. Выявляет атрибуты параметра и предоставляет доступ к метаданным параметра. Объекты этого класса должны выделяться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 1000
url: /ru/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Выявляет атрибуты параметра и предоставляет доступ к метаданным параметра. Объекты этого класса должны выделяться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class ParameterInfo : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Получает значение по умолчанию параметра. |
| [get_IsIn](./get_isin/)() const | Возвращает значение, указывающее, является ли этот параметр входным. |
| [get_IsOptional](./get_isoptional/)() const | Возвращает значение, указывающее, является ли этот параметр необязательным. |
| [get_IsOut](./get_isout/)() const | Возвращает значение, указывающее, является ли этот параметр выходным. |
| [get_IsRetval](./get_isretval/)() const | Возвращает значение, указывающее, является ли этот параметр параметром возврата. |
| [get_Name](./get_name/)() const | Возвращает имя параметра. |
| [get_ParameterType](./get_parametertype/)() const | Возвращает тип этого параметра. |
| [get_Position](./get_position/)() const | Возвращает нулевой индекс позиции параметра в формальном списке параметров. |
| [ParameterInfo](./parameterinfo/)() | Инициализирует новый экземпляр класса [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Инициализирует новый экземпляр класса [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Устанавливает имя параметра. |
| [SetOptional](./setoptional/)(bool) | Устанавливает флаг необязательности. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Устанавливает тип параметра. |
| [SetPosition](./setposition/)(int) | Устанавливает позицию параметра в списке параметров. |
| [ToString](./tostring/)() const override | Возвращает строку, представляющую текущий объект [ParameterInfo](./). |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
