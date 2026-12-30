---
title: "System::Xml::XPath::XPathNavigator::SelectDescendants metod"
linktitle: "SelectDescendants"
second_title: "Aspose.Font för C++"
description: "System::Xml::XPath::XPathNavigator::SelectDescendants metod. Väljer alla efterkommande noder till den aktuella noden med det lokala namnet och namespace-URI som anges i C++."
type: docs
weight: 7400
url: /sv/cpp/system.xml.xpath/xpathnavigator/selectdescendants/
---
## XPathNavigator::SelectDescendants(String, String, bool) method


Väljer alla underordnade noder till den aktuella noden med det angivna lokala namnet och namnrymds‑URI:n.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectDescendants(String name, String namespaceURI, bool matchSelf)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | Sträng | Det lokala namnet på de efterkommande noderna. |
| namespaceURI | Sträng | Namespace-URI för de efterkommande noderna. |
| matchSelf | bool | **true** för att inkludera kontextnoden i urvalet; annars **false**. |

### ReturnValue

En [XPathNodeIterator](../../xpathnodeiterator/) som innehåller de valda noderna.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::SelectDescendants(XPathNodeType, bool) method


Väljer alla efterkommande noder till den aktuella noden som har en matchande [XPathNodeType](../../xpathnodetype/).

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectDescendants(XPathNodeType type, bool matchSelf)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| type | XPathNodeType | [XPathNodeType](../../xpathnodetype/) för de efterkommande noderna. |
| matchSelf | bool | **true** för att inkludera kontextnoden i urvalet; annars **false**. |

### ReturnValue

En [XPathNodeIterator](../../xpathnodeiterator/) som innehåller de valda noderna.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Enum [XPathNodeType](../../xpathnodetype/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
