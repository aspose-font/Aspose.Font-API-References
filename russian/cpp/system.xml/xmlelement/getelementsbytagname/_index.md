---
title: "System::Xml::XmlElement::GetElementsByTagName метод"
linktitle: "GetElementsByTagName"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlElement::GetElementsByTagName метод. Возвращает XmlNodeList, содержащий список всех дочерних элементов, которые соответствуют указанным значениям XmlElement::get_LocalName и XmlElement::get_NamespaceURI в C++."
type: docs
weight: 1500
url: /ru/cpp/system.xml/xmlelement/getelementsbytagname/
---
## XmlElement::GetElementsByTagName(String, String) method


Возвращает [XmlNodeList](../../xmlnodelist/), содержащий список всех дочерних элементов, которые соответствуют указанным значениям [XmlElement::get_LocalName](../get_localname/) и [XmlElement::get_NamespaceURI](../get_namespaceuri/).

```cpp
virtual SharedPtr<XmlNodeList> System::Xml::XmlElement::GetElementsByTagName(String localName, String namespaceURI)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| localName | Строка | Локальное имя для сопоставления. Символ звёздочки (*) — специальное значение, которое соответствует всем тегам. |
| namespaceURI | Строка | URI пространства имён для сопоставления. |

### ReturnValue

[XmlNodeList](../../xmlnodelist/) с списком всех соответствующих узлов. Список пуст, если соответствующих узлов нет.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNodeList](../../xmlnodelist/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::GetElementsByTagName(String) method


Возвращает [XmlNodeList](../../xmlnodelist/), содержащий список всех дочерних элементов, которые соответствуют указанному [XmlElement::get_Name](../get_name/).

```cpp
virtual SharedPtr<XmlNodeList> System::Xml::XmlElement::GetElementsByTagName(String name)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Тег имени для сопоставления. Это квалифицированное имя. Оно сравнивается со значением **get_Name** соответствующего узла. Символ звёздочки (*) — специальное значение, которое соответствует всем тегам. |

### ReturnValue

[XmlNodeList](../../xmlnodelist/) с списком всех соответствующих узлов. Список пуст, если соответствующих узлов нет.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNodeList](../../xmlnodelist/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
