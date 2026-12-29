---
title: "طريقة System::Xml::IXmlNamespaceResolver::GetNamespacesInScope"
linktitle: "GetNamespacesInScope"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::IXmlNamespaceResolver::GetNamespacesInScope. تُرجع مجموعة من تعيينات البادئة-مساحة الاسم المعرفة والمتاحة حاليًا في النطاق في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml/ixmlnamespaceresolver/getnamespacesinscope/
---
## IXmlNamespaceResolver::GetNamespacesInScope method


يرجع مجموعة من تعيينات البادئة-المساحة الاسمية المعرفة والتي هي حاليًا ضمن النطاق.

```cpp
virtual SharedPtr<Collections::Generic::IDictionary<String, String>> System::Xml::IXmlNamespaceResolver::GetNamespacesInScope(XmlNamespaceScope scope)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| scope | XmlNamespaceScope | قيمة [XmlNamespaceScope](../../xmlnamespacescope/) التي تحدد نوع عقد مساحات الاسم التي يجب إرجاعها. |

### ReturnValue

مجموعة IDictionary التي تحتوي على مساحات الاسم الحالية المتوفرة في النطاق.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [String](../../../system/string/)
* Enum [XmlNamespaceScope](../../xmlnamespacescope/)
* Class [IXmlNamespaceResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
