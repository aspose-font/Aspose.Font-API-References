---
title: "Класс System::Xml::Schema::XmlSchemaAppInfo"
linktitle: "XmlSchemaAppInfo"
second_title: "Aspose.Font для C++"
description: "Класс System::Xml::Schema::XmlSchemaAppInfo. Представляет элемент appinfo Консорциума Всемирной паутины (W3C) в C++."
type: docs
weight: 1000
url: /ru/cpp/system.xml.schema/xmlschemaappinfo/
---
## XmlSchemaAppInfo class


Представляет элемент **appinfo** Консорциума World Wide [Web](../../system.web/) (W3C).

```cpp
class XmlSchemaAppInfo : public System::Xml::Schema::XmlSchemaObject
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_Markup](./get_markup/)() | Возвращает массив объектов [XmlNode](../../system.xml/xmlnode/), представляющих дочерние узлы **appinfo**. |
| [get_Source](./get_source/)() | Возвращает источник информации приложения. |
| [set_Markup](./set_markup/)(const ArrayPtr\<SharedPtr\<XmlNode\>\>\&) | Устанавливает массив объектов [XmlNode](../../system.xml/xmlnode/), представляющих дочерние узлы **appinfo**. |
| [set_Source](./set_source/)(const String\&) | Устанавливает источник информации приложения. |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [Ptr](./ptr/) | Псевдоним для shared pointer к экземпляру этого класса. |
## Примечания



Объекты этого класса должны выделяться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляры этого типа в стеке или с использованием оператора new, так как это приведёт к ошибкам времени выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

## См. также

* Class [XmlSchemaObject](../xmlschemaobject/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
