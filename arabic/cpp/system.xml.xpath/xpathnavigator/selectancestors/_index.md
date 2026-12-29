---
title: "طريقة System::Xml::XPath::XPathNavigator::SelectAncestors"
linktitle: "SelectAncestors"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XPath::XPathNavigator::SelectAncestors. تختار جميع عقد الأسلاف للعقدة الحالية التي لها الاسم المحلي المحدد ومعرف الفضاء الاسمي في C++."
type: docs
weight: 7200
url: /ar/cpp/system.xml.xpath/xpathnavigator/selectancestors/
---
## XPathNavigator::SelectAncestors(String, String, bool) method


يحدد جميع عقد الأسلاف للعقدة الحالية التي لها الاسم المحلي المحدد وعنوان URI لمساحة الاسم.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectAncestors(String name, String namespaceURI, bool matchSelf)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | سلسلة | الاسم المحلي لعقد الأسلاف. |
| namespaceURI | سلسلة | معرف الفضاء الاسمي لعقد الأسلاف. |
| matchSelf | bool | لتضمين عقدة السياق في الاختيار، **true**؛ وإلا، **false**. |

### ReturnValue

كائن [XPathNodeIterator](../../xpathnodeiterator/) يحتوي على العقد المحددة. العقد المرتجعة تكون بترتيب مستند عكسي.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::SelectAncestors(XPathNodeType, bool) method


تختار جميع عقد الأسلاف للعقدة الحالية التي لها [XPathNodeType](../../xpathnodetype/) مطابق.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::SelectAncestors(XPathNodeType type, bool matchSelf)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| type | XPathNodeType | [XPathNodeType](../../xpathnodetype/) لعقد الأسلاف. |
| matchSelf | bool | لتضمين عقدة السياق في الاختيار، **true**؛ وإلا، **false**. |

### ReturnValue

كائن [XPathNodeIterator](../../xpathnodeiterator/) يحتوي على العقد المحددة. العقد المرتجعة تكون بترتيب مستند عكسي.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Enum [XPathNodeType](../../xpathnodetype/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
