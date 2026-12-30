---
title: "System::Xml::XmlNamespaceManager::GetNamespacesInScope طريقة"
linktitle: "GetNamespacesInScope"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlNamespaceManager::GetNamespacesInScope طريقة. تُرجِع مجموعة من أسماء المجالات (namespace) التي تُعَرَّف بالمفتاح البادئة والتي يمكن استخدامها لتعداد المجالات الحالية في النطاق في C++."
type: docs
weight: 600
url: /ar/cpp/system.xml/xmlnamespacemanager/getnamespacesinscope/
---
## XmlNamespaceManager::GetNamespacesInScope method


يعيد مجموعة من أسماء المساحات الاسمية مفهرسة بالبادئة يمكن استخدامها لتعداد المساحات الاسمية الحالية في النطاق.

```cpp
SharedPtr<Collections::Generic::IDictionary<String, String>> System::Xml::XmlNamespaceManager::GetNamespacesInScope(XmlNamespaceScope scope) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| النطاق | XmlNamespaceScope | قيمة تعداد تحدد نوع عقد المجال (namespace) التي يجب إرجاعها. |

### ReturnValue

مجموعة من أزواج المجال (namespace) والبادئة الحالية في النطاق.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [String](../../../system/string/)
* Enum [XmlNamespaceScope](../../xmlnamespacescope/)
* Class [XmlNamespaceManager](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
