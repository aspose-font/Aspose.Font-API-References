---
title: "طريقة System::Xml::XmlNodeReader::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNodeReader::LookupNamespace. تحل محل بادئة مساحة الاسم في نطاق العنصر الحالي في C++."
type: docs
weight: 2500
url: /ar/cpp/system.xml/xmlnodereader/lookupnamespace/
---
## XmlNodeReader::LookupNamespace method


يحلّ بادئة مساحة الاسم في نطاق العنصر الحالي.

```cpp
String System::Xml::XmlNodeReader::LookupNamespace(const String &prefix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| البادئة | const String\& | البادئة التي تريد حل URI مساحة الاسم الخاصة بها. لمطابقة مساحة الاسم الافتراضية، مرر سلسلة فارغة. لا يلزم أن تكون هذه السلسلة مُذابة. |

### ReturnValue

URI مساحة الاسم التي تُطابقها البادئة أو **nullptr** إذا لم يتم العثور على بادئة مطابقة.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
