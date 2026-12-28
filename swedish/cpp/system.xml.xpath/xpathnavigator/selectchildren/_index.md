---
title: "System::Xml::XPath::XPathNavigator::SelectChildren metod"
linktitle: "SelectChildren"
second_title: "Aspose.Font för C++"
description: "System::Xml::XPath::XPathNavigator::SelectChildren metod. Väljer alla barnnoder för den aktuella noden som har det lokala namnet och namnrymds-URI som anges i C++."
type: docs
weight: 7300
url: /sv/cpp/system.xml.xpath/xpathnavigator/selectchildren/
---
## XPathNavigator::SelectChildren(String, String) method


Väljer alla barnnoder till den aktuella noden som har det angivna lokala namnet och namnrymds‑URI:n.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectChildren(String name, String namespaceURI)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | Sträng | Det lokala namnet på barnnoderna. |
| namespaceURI | Sträng | Namnrymd-URI:n för barnnoderna. |

### ReturnValue

En [XPathNodeIterator](../../xpathnodeiterator/) som innehåller de valda noderna.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::SelectChildren(XPathNodeType) method


Väljer alla barnnoder för den aktuella noden som har den matchande [XPathNodeType](../../xpathnodetype/).

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectChildren(XPathNodeType type)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| type | XPathNodeType | Den [XPathNodeType](../../xpathnodetype/) för barnnoderna. |

### ReturnValue

En [XPathNodeIterator](../../xpathnodeiterator/) som innehåller de valda noderna.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Enum [XPathNodeType](../../xpathnodetype/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
