---
title: "System::Xml::Schema::XmlSchemaValidator::ValidateWhitespace метод"
linktitle: "ValidateWhitespace"
second_title: "Aspose.Font для C++"
description: "System::Xml::Schema::XmlSchemaValidator::ValidateWhitespace method. Проверяет, разрешён ли пробел в указанной строке в текущем контексте элемента, и собирает пробелы для проверки, если текущий элемент имеет простой контент, в C++."
type: docs
weight: 2100
url: /ru/cpp/system.xml.schema/xmlschemavalidator/validatewhitespace/
---
## XmlSchemaValidator::ValidateWhitespace(const String\&) method


Проверяет, разрешены ли пробельные символы в указанной **string** в текущем контексте элемента, и собирает пробельные символы для проверки, если текущий элемент имеет простое содержимое.

```cpp
void System::Xml::Schema::XmlSchemaValidator::ValidateWhitespace(const String &elementValue)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| elementValue | const String\& | Пробел **string** для проверки в текущем контексте элемента. |

## См. также

* Class [String](../../../system/string/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaValidator::ValidateWhitespace(XmlValueGetter) method


Проверяет, разрешён ли пробел, возвращаемый указанным объектом [XmlValueGetter](../../xmlvaluegetter/), в текущем контексте элемента, и собирает пробелы для проверки, если текущий элемент имеет простой контент.

```cpp
void System::Xml::Schema::XmlSchemaValidator::ValidateWhitespace(XmlValueGetter elementValue)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| elementValue | XmlValueGetter | Обратный вызов [XmlValueGetter](../../xmlvaluegetter/), используемый для передачи значения пробела в виде типа, совместимого с типом языка определения XML [Schema](../../) (XSD) атрибута. |

## См. также

* Typedef [XmlValueGetter](../../xmlvaluegetter/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
