---
title: "Метод System::Xml::XmlNodeReader::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font для C++"
description: "Метод System::Xml::XmlNodeReader::LookupNamespace. Разрешает префикс пространства имён в области текущего элемента в C++."
type: docs
weight: 2500
url: /ru/cpp/system.xml/xmlnodereader/lookupnamespace/
---
## XmlNodeReader::LookupNamespace method


Разрешает префикс пространства имён в области действия текущего элемента.

```cpp
String System::Xml::XmlNodeReader::LookupNamespace(const String &prefix) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| prefix | const String\& | Префикс, пространство имён которого вы хотите разрешить. Чтобы сопоставить пространство имён по умолчанию, передайте пустую строку. Эта строка не обязана быть атомизирована. |

### ReturnValue

URI пространства имён, к которому привязан префикс, или **nullptr**, если соответствующий префикс не найден.

## См. также

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
