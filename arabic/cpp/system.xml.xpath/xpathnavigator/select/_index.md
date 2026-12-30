---
title: "System::Xml::XPath::XPathNavigator::Select طريقة"
linktitle: "اختيار"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XPath::XPathNavigator::Select طريقة. يختار مجموعة عقد باستخدام XPathExpression المحدد في C++."
type: docs
weight: 7100
url: /ar/cpp/system.xml.xpath/xpathnavigator/select/
---
## XPathNavigator::Select(SharedPtr\<XPathExpression\>) method


يختار مجموعة عقد باستخدام [XPathExpression](../../xpathexpression/) المحدد.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::Select(SharedPtr<XPathExpression> expr)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| expr | SharedPtr\<XPathExpression\> | كائن [XPathExpression](../../xpathexpression/) يحتوي على استعلام الـ [XPath](../../) المجمّع. |

### ReturnValue

‏[XPathNodeIterator](../../xpathnodeiterator/) يشير إلى مجموعة العقد المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [XPathExpression](../../xpathexpression/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::Select(String) method


يختار مجموعة عقد، باستخدام تعبير [XPath](../../) المحدد.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::Select(String xpath)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xpath | String | [String](../../../system/string/) تمثّل تعبيرًا [XPath](../../). |

### ReturnValue

‏[XPathNodeIterator](../../xpathnodeiterator/) يشير إلى مجموعة العقد المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::Select(String, SharedPtr\<IXmlNamespaceResolver\>) method


يختار مجموعة عقد باستخدام تعبير [XPath](../../) المحدد مع كائن [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) المحدد لحل بادئات المساحات الاسمية.

```cpp
virtual SharedPtr<XPathNodeIterator> System::Xml::XPath::XPathNavigator::Select(String xpath, SharedPtr<IXmlNamespaceResolver> resolver)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xpath | String | [String](../../../system/string/) تمثّل تعبيرًا [XPath](../../). |
| resolver | SharedPtr\<IXmlNamespaceResolver\> | كائن [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) المستخدم لحل بادئات النطاق. |

### ReturnValue

‏[XPathNodeIterator](../../xpathnodeiterator/) يشير إلى مجموعة العقد المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNodeIterator](../../xpathnodeiterator/)
* Class [String](../../../system/string/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
