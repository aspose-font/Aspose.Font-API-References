---
title: "System::Xml::XPath::XPathNodeIterator::get_Current طريقة"
linktitle: "get_Current"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XPath::XPathNodeIterator::get_Current طريقة. عند تجاوزها في فئة مشتقة، تحصل على كائن XPathNavigator لهذا XPathNodeIterator، مع وضعه على عقدة السياق الحالية في C++."
type: docs
weight: 400
url: /ar/cpp/system.xml.xpath/xpathnodeiterator/get_current/
---
## XPathNodeIterator::get_Current method


عند تجاوزها في فئة مشتقة، تحصل على كائن [XPathNavigator](../../xpathnavigator/) لهذا [XPathNodeIterator](../)، مع وضعه على عقدة السياق الحالية.

```cpp
virtual const SharedPtr<XPathNavigator> & System::Xml::XPath::XPathNodeIterator::get_Current()=0
```


### ReturnValue

كائن [XPathNavigator](../../xpathnavigator/) موضع على عقدة السياق التي تم اختيار مجموعة العقد منها. يجب استدعاء طريقة [XPathNodeIterator::MoveNext](../movenext/) لتحريك الـ [XPathNodeIterator](../) إلى أول عقدة في المجموعة المحددة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNavigator](../../xpathnavigator/)
* Class [XPathNodeIterator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
