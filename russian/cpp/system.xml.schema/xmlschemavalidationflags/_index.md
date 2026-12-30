---
title: "System::Xml::Schema::XmlSchemaValidationFlags перечисление"
linktitle: "XmlSchemaValidationFlags"
second_title: "Aspose.Font для C++"
description: "System::Xml::Schema::XmlSchemaValidationFlags перечисление. Указывает параметры проверки схемы, используемые классами XmlSchemaValidator и XmlReader в C++."
type: docs
weight: 7900
url: /ru/cpp/system.xml.schema/xmlschemavalidationflags/
---
## XmlSchemaValidationFlags enum


Указывает параметры проверки схемы, используемые классами [XmlSchemaValidator](../xmlschemavalidator/) и [XmlReader](../../system.xml/xmlreader/).

```cpp
enum class XmlSchemaValidationFlags
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | 0 | Не обрабатывать ограничения идентичности, встроенные схемы, подсказки о расположении схемы или сообщать о предупреждениях проверки схемы. |
| ProcessInlineSchema | 1 | Обрабатывать встроенные схемы, встречающиеся при проверке. |
| ProcessSchemaLocation | 2 | Обрабатывать подсказки о расположении схемы (**xsi:schemaLocation**, **xsi:noNamespaceSchemaLocation**), встречающиеся при проверке. |
| ReportValidationWarnings | 4 | Сообщать о предупреждениях проверки схемы, встречающихся при проверке. |
| ProcessIdentityConstraints | 8 | Обрабатывать ограничения идентичности (**xs:ID**, **xs:IDREF**, **xs:key**, **xs:keyref**, **xs:unique**), встречающиеся при проверке. |
| AllowXmlAttributes | 16 | Разрешать атрибуты xml:* даже если они не определены в схеме. Атрибуты будут проверяться на основе их типа данных. |

## См. также

* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
