---
title: "طريقة System::Xml::XmlAttribute::InsertBefore"
linktitle: "InsertBefore"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlAttribute::InsertBefore. تُدرج العقدة المحددة مباشرةً قبل عقدة الإشارة المحددة في C++."
type: docs
weight: 1500
url: /ar/cpp/system.xml/xmlattribute/insertbefore/
---
## XmlAttribute::InsertBefore method


يدرج العقدة المحددة مباشرةً قبل عقدة الإشارة المحددة.

```cpp
SharedPtr<XmlNode> System::Xml::XmlAttribute::InsertBefore(SharedPtr<XmlNode> newChild, SharedPtr<XmlNode> refChild) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| newChild | SharedPtr\<XmlNode\> | العقدة [XmlNode](../../xmlnode/) المراد إدراجها. |
| refChild | SharedPtr\<XmlNode\> | العقدة [XmlNode](../../xmlnode/) التي هي عقدة الإشارة. الـ **newChild** يُوضَع قبل هذه العقدة. |

### ReturnValue

العقدة [XmlNode](../../xmlnode/) المُدرَجة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlAttribute](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
