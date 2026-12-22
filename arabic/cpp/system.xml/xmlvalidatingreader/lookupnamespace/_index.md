---
title: "طريقة System::Xml::XmlValidatingReader::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlValidatingReader::LookupNamespace. تحلّ صفة مساحة الاسم في نطاق العنصر الحالي في C++."
type: docs
weight: 3400
url: /ar/cpp/system.xml/xmlvalidatingreader/lookupnamespace/
---
## XmlValidatingReader::LookupNamespace method


يحلّ بادئة مساحة الاسم في نطاق العنصر الحالي.

```cpp
String System::Xml::XmlValidatingReader::LookupNamespace(const String &prefix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| البادئة | const String\& | الصِفَة التي تريد حل معرف المورد الموحد (URI) الخاص بمساحة الاسم لها. لمطابقة مساحة الاسم الافتراضية، مرّر سلسلة فارغة. |

### ReturnValue

URI مساحة الاسم التي تُطابقها البادئة أو **nullptr** إذا لم يتم العثور على بادئة مطابقة.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
