---
title: "طريقة System::Xml::XmlNamedNodeMap::SetNamedItem"
linktitle: "SetNamedItem"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNamedNodeMap::SetNamedItem. تُضيف XmlNode باستخدام قيمتها من XmlNode::get_Name في C++."
type: docs
weight: 1000
url: /ar/cpp/system.xml/xmlnamednodemap/setnameditem/
---
## XmlNamedNodeMap::SetNamedItem method


يضيف [XmlNode](../../xmlnode/) باستخدام قيمتها [XmlNode::get_Name](../../xmlnode/get_name/).

```cpp
virtual SharedPtr<XmlNode> System::Xml::XmlNamedNodeMap::SetNamedItem(SharedPtr<XmlNode> node)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| node | SharedPtr\<XmlNode\> | عقدة [XmlNode](../../xmlnode/) لتخزينها في [XmlNamedNodeMap](../). إذا كانت هناك عقدة بنفس الاسم موجودة بالفعل في الخريطة، يتم استبدالها بالعقدة الجديدة. |

### ReturnValue

إذا كانت **node** تستبدل عقدة موجودة بنفس الاسم، تُرجَع العقدة القديمة؛ وإلا، تُرجَع **nullptr**.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlNamedNodeMap](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
