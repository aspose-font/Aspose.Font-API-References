---
title: "System::Xml::XmlAttribute::InsertAfter طريقة"
linktitle: "InsertAfter"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlAttribute::InsertAfter طريقة. تُدرج العقدة المحددة مباشرةً بعد عقدة الإشارة المحددة في C++."
type: docs
weight: 1400
url: /ar/cpp/system.xml/xmlattribute/insertafter/
---
## XmlAttribute::InsertAfter method


يدرج العقدة المحددة مباشرةً بعد عقدة الإشارة المحددة.

```cpp
SharedPtr<XmlNode> System::Xml::XmlAttribute::InsertAfter(SharedPtr<XmlNode> newChild, SharedPtr<XmlNode> refChild) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| newChild | SharedPtr\<XmlNode\> | العقدة [XmlNode](../../xmlnode/) المراد إدراجها. |
| refChild | SharedPtr\<XmlNode\> | العقدة [XmlNode](../../xmlnode/) التي هي عقدة الإشارة. يتم وضع **newChild** بعد **refChild**. |

### ReturnValue

العقدة [XmlNode](../../xmlnode/) المُدرَجة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlAttribute](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
