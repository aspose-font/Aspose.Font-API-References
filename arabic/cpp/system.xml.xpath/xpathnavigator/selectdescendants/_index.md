---
title: "System::Xml::XPath::XPathNavigator::SelectDescendants method"
linktitle: "SelectDescendants"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XPath::XPathNavigator::SelectDescendants method. يختار جميع العقد التابعة للعقدة الحالية بالاسم المحلي ومعرف URI للمساحة الاسمية المحددين في C++."
type: docs
weight: 7400
url: /ar/cpp/system.xml.xpath/xpathnavigator/selectdescendants/
---
## XPathNavigator::SelectDescendants(String, String, bool) method


يحدد جميع العقد المتفرعة للعقدة الحالية التي لها الاسم المحلي وعنوان URI لمساحة الاسم المحددين.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectDescendants(String name, String namespaceURI, bool matchSelf)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | الاسم المحلي للعقد التابعة. |
| namespaceURI | سلسلة | معرف URI للمساحة الاسمية للعقد التابعة. |
| matchSelf | bool | **true** لتضمين عقدة السياق في الاختيار؛ وإلا **false**. |

### ReturnValue

[XPathNodeIterator](../../xpathnodeiterator/) يحتوي على العقد المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::SelectDescendants(XPathNodeType, bool) method


يختار جميع العقد التابعة للعقدة الحالية التي لها [XPathNodeType](../../xpathnodetype/) مطابقة.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectDescendants(XPathNodeType type, bool matchSelf)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| type | XPathNodeType | [XPathNodeType](../../xpathnodetype/) للعقد التابعة. |
| matchSelf | bool | **true** لتضمين عقدة السياق في الاختيار؛ وإلا **false**. |

### ReturnValue

[XPathNodeIterator](../../xpathnodeiterator/) يحتوي على العقد المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Enum [XPathNodeType](../../xpathnodetype/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
