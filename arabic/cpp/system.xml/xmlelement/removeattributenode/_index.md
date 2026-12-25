---
title: "طريقة System::Xml::XmlElement::RemoveAttributeNode"
linktitle: "RemoveAttributeNode"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlElement::RemoveAttributeNode. يزيل XmlAttribute المحدد في C++."
type: docs
weight: 2100
url: /ar/cpp/system.xml/xmlelement/removeattributenode/
---
## XmlElement::RemoveAttributeNode(SharedPtr\<XmlAttribute\>) method


يزيل [XmlAttribute](../../xmlattribute/) المحدد.

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::RemoveAttributeNode(SharedPtr<XmlAttribute> oldAttr)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| oldAttr | SharedPtr\<XmlAttribute\> | العقدة [XmlAttribute](../../xmlattribute/) التي سيتم إزالتها. إذا كان للخاصية التي أزيلت قيمة افتراضية، فسيتم استبدالها فورًا. |

### ReturnValue

العنصر المُزال [XmlAttribute](../../xmlattribute/) أو **nullptr** إذا لم يكن **oldAttr** عقدة صفة من [XmlElement](../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::RemoveAttributeNode(String, String) method


يزيل [XmlAttribute](../../xmlattribute/) المحدد بالاسم المحلي ومعرف مساحة الاسم. (إذا كان للصفة المُزالة قيمة افتراضية، يتم استبدالها فورًا).

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::RemoveAttributeNode(String localName, String namespaceURI)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | سلسلة | الاسم المحلي للخاصية. |
| namespaceURI | سلسلة | مسار URI للمساحة الاسمية للخاصية. |

### ReturnValue

العنصر المُزال [XmlAttribute](../../xmlattribute/) أو **nullptr** إذا لم يكن لدى [XmlElement](../) عقدة صفة مطابقة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
