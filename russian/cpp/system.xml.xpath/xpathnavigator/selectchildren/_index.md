---
title: "System::Xml::XPath::XPathNavigator::SelectChildren метод"
linktitle: "SelectChildren"
second_title: "Aspose.Font для C++"
description: "System::Xml::XPath::XPathNavigator::SelectChildren метод. Выбирает все дочерние узлы текущего узла, у которых локальное имя и URI пространства имён указаны в C++."
type: docs
weight: 7300
url: /ru/cpp/system.xml.xpath/xpathnavigator/selectchildren/
---
## XPathNavigator::SelectChildren(String, String) method


Выбирает все дочерние узлы текущего узла, имеющие указанные локальное имя и URI пространства имён.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectChildren(String name, String namespaceURI)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Локальное имя дочерних узлов. |
| namespaceURI | Строка | URI пространства имён дочерних узлов. |

### ReturnValue

Экземпляр [XPathNodeIterator](../../xpathnodeiterator/), содержащий выбранные узлы.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::SelectChildren(XPathNodeType) method


Выбирает все дочерние узлы текущего узла, у которых совпадает [XPathNodeType](../../xpathnodetype/).

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectChildren(XPathNodeType type)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| type | XPathNodeType | [XPathNodeType](../../xpathnodetype/) дочерних узлов. |

### ReturnValue

Экземпляр [XPathNodeIterator](../../xpathnodeiterator/), содержащий выбранные узлы.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Enum [XPathNodeType](../../xpathnodetype/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
