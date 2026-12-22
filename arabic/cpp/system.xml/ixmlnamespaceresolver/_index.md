---
title: "System::Xml::IXmlNamespaceResolver class"
linktitle: "IXmlNamespaceResolver"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::IXmlNamespaceResolver class. يوفر وصولًا للقراءة فقط إلى مجموعة من تعيينات البادئات والمساحات الاسمية في C++."
type: docs
weight: 400
url: /ar/cpp/system.xml/ixmlnamespaceresolver/
---
## IXmlNamespaceResolver class


يوفر وصولًا للقراءة فقط إلى مجموعة من ربطات البادئة والمساحات الاسمية.

```cpp
class IXmlNamespaceResolver : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [GetNamespacesInScope](./getnamespacesinscope/)(XmlNamespaceScope) | يرجع مجموعة من تعيينات البادئة-المساحة الاسمية المعرفة والتي هي حاليًا ضمن النطاق. |
| virtual [LookupNamespace](./lookupnamespace/)(const String\&) | يرجع URI للمساحة الاسمية المرتبط بالبادئة المحددة. |
| virtual [LookupPrefix](./lookupprefix/)(const String\&) | يرجع البادئة التي تم ربطها بـ URI للمساحة الاسمية المحددة. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
