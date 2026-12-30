---
title: "System::Xml::XmlReader::LookupNamespace طريقة"
linktitle: "LookupNamespace"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlReader::LookupNamespace طريقة. عند تجاوزها في فئة مشتقة، تحل بادئة مساحة اسم في نطاق العنصر الحالي في C++."
type: docs
weight: 3100
url: /ar/cpp/system.xml/xmlreader/lookupnamespace/
---
## XmlReader::LookupNamespace method


عند تجاوزها في فئة مشتقة، يحل بادئة مساحة الاسم في نطاق العنصر الحالي.

```cpp
virtual String System::Xml::XmlReader::LookupNamespace(const String &prefix)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| البادئة | const String\& | البادئة التي تريد حل URI مساحة الاسم الخاصة بها. لمطابقة مساحة الاسم الافتراضية، مرّر سلسلة فارغة. |

### ReturnValue

URI مساحة الاسم التي تُطابقها البادئة أو **nullptr** إذا لم يتم العثور على بادئة مطابقة.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
