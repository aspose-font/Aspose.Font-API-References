---
title: "Метод System::Xml::XmlNodeReader::MoveToAttribute"
linktitle: "MoveToAttribute"
second_title: "Aspose.Font для C++"
description: "Метод System::Xml::XmlNodeReader::MoveToAttribute. Переходит к атрибуту с указанным индексом в C++."
type: docs
weight: 2600
url: /ru/cpp/system.xml/xmlnodereader/movetoattribute/
---
## XmlNodeReader::MoveToAttribute(int32_t) method


Переходит к атрибуту с указанным индексом.

```cpp
void System::Xml::XmlNodeReader::MoveToAttribute(int32_t attributeIndex) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeIndex | int32_t | Индекс атрибута. |

## См. также

* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlNodeReader::MoveToAttribute(String) method


Переходит к атрибуту с указанным именем.

```cpp
bool System::Xml::XmlNodeReader::MoveToAttribute(String name) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Полное имя атрибута. |

### ReturnValue

**true** if the attribute is found; otherwise, **false**. If **false**, the reader's position does not change.

## См. также

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlNodeReader::MoveToAttribute(String, String) method


Переходит к атрибуту с указанным локальным именем и URI пространства имён.

```cpp
bool System::Xml::XmlNodeReader::MoveToAttribute(String name, String namespaceURI) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Локальное имя атрибута. |
| namespaceURI | Строка | URI пространства имён атрибута. |

### ReturnValue

**true** if the attribute is found; otherwise, **false**. If **false**, the reader's position does not change.

## См. также

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
