---
title: "طريقة System::Xml::XmlReader::ReadElementContentAs"
linktitle: "ReadElementContentAs"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlReader::ReadElementContentAs. تقرأ محتوى العنصر كنوع الطلب في C++."
type: docs
weight: 5200
url: /ar/cpp/system.xml/xmlreader/readelementcontentas/
---
## XmlReader::ReadElementContentAs(const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>) method


تقرا محتوى العنصر كالنوع المطلوب.

```cpp
virtual SharedPtr<Object> System::Xml::XmlReader::ReadElementContentAs(const TypeInfo &returnType, SharedPtr<IXmlNamespaceResolver> namespaceResolver)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| returnType | const TypeInfo\& | نوع القيمة التي سيتم إرجاعها. |
| namespaceResolver | SharedPtr\<IXmlNamespaceResolver\> | كائن [IXmlNamespaceResolver](../../ixmlnamespaceresolver/) يُستخدم لحل أي بادئات مساحة اسم مرتبطة بتحويل النوع. |

### ReturnValue

محتوى العنصر محوَّل إلى الكائن المكتوب بالنوع المطلوب.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../ixmlnamespaceresolver/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementContentAs(const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>, String, String) method


يتحقق من أن الاسم المحلي المحدد ومسار URI للمساحة الاسمية يطابقان ما للعنصر الحالي، ثم يقرأ محتوى العنصر كالنوع المطلوب.

```cpp
virtual SharedPtr<Object> System::Xml::XmlReader::ReadElementContentAs(const TypeInfo &returnType, SharedPtr<IXmlNamespaceResolver> namespaceResolver, String localName, String namespaceURI)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| returnType | const TypeInfo\& | نوع القيمة التي سيتم إرجاعها. |
| namespaceResolver | SharedPtr\<IXmlNamespaceResolver\> | كائن [IXmlNamespaceResolver](../../ixmlnamespaceresolver/) يُستخدم لحل أي بادئات مساحة اسم مرتبطة بتحويل النوع. |
| localName | سلسلة | الاسم المحلي للعنصر. |
| namespaceURI | سلسلة | معرف URI للمساحة الاسمية للعنصر. |

### ReturnValue

محتوى العنصر محوَّل إلى الكائن المكتوب بالنوع المطلوب.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../ixmlnamespaceresolver/)
* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
