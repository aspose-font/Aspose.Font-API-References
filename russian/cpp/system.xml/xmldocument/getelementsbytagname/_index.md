---
title: "Метод System::Xml::XmlDocument::GetElementsByTagName"
linktitle: "GetElementsByTagName"
second_title: "Aspose.Font для C++"
description: "Метод System::Xml::XmlDocument::GetElementsByTagName. Возвращает XmlNodeList, содержащий список всех дочерних элементов, соответствующих указанным XmlDocument::get_LocalName и XmlNode::get_NamespaceURI, в C++."
type: docs
weight: 3200
url: /ru/cpp/system.xml/xmldocument/getelementsbytagname/
---
## XmlDocument::GetElementsByTagName(String, String) method


Возвращает [XmlNodeList](../../xmlnodelist/), содержащий список всех дочерних элементов, соответствующих указанным [XmlDocument::get_LocalName](../get_localname/) и [XmlNode::get_NamespaceURI](../../xmlnode/get_namespaceuri/).

```cpp
virtual SharedPtr<XmlNodeList> System::Xml::XmlDocument::GetElementsByTagName(String localName, String namespaceURI)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| localName | Строка | LocalName для сопоставления. Специальное значение **\"*\"** соответствует всем тегам. |
| namespaceURI | Строка | NamespaceURI для сопоставления. |

### ReturnValue

[XmlNodeList](../../xmlnodelist/) содержит список всех соответствующих узлов. Если ни один узел не соответствует указанным **localName** и **namespaceURI**, возвращаемая коллекция будет пустой.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNodeList](../../xmlnodelist/)
* Class [String](../../../system/string/)
* Class [XmlDocument](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlDocument::GetElementsByTagName(String) method


Возвращает [XmlNodeList](../../xmlnodelist/), содержащий список всех дочерних элементов, соответствующих указанному имени.

```cpp
virtual SharedPtr<XmlNodeList> System::Xml::XmlDocument::GetElementsByTagName(String name)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Полное имя для сопоставления. Оно сравнивается со значением **get_Name** соответствующего узла. Специальное значение **\"*\"** соответствует всем тегам. |

### ReturnValue

[XmlNodeList](../../xmlnodelist/) содержит список всех соответствующих узлов. Если ни один узел не соответствует **name**, возвращаемая коллекция будет пустой.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNodeList](../../xmlnodelist/)
* Class [String](../../../system/string/)
* Class [XmlDocument](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
