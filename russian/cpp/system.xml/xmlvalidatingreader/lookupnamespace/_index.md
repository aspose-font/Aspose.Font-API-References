---
title: "System::Xml::XmlValidatingReader::LookupNamespace method"
linktitle: "LookupNamespace"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlValidatingReader::LookupNamespace method. Разрешает префикс пространства имён в области текущего элемента в C++."
type: docs
weight: 3400
url: /ru/cpp/system.xml/xmlvalidatingreader/lookupnamespace/
---
## XmlValidatingReader::LookupNamespace method


Разрешает префикс пространства имён в области действия текущего элемента.

```cpp
String System::Xml::XmlValidatingReader::LookupNamespace(const String &prefix) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| prefix | const String\& | Префикс, URI (Uniform Resource Identifier) пространства имён которого вы хотите разрешить. Чтобы сопоставить пространство имён по умолчанию, передайте пустую строку. |

### ReturnValue

URI пространства имён, к которому привязан префикс, или **nullptr**, если соответствующий префикс не найден.

## См. также

* Class [String](../../../system/string/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
