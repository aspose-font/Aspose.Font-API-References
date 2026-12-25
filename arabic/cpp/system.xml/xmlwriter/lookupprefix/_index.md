---
title: "طريقة System::Xml::XmlWriter::LookupPrefix"
linktitle: "LookupPrefix"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlWriter::LookupPrefix. عند تجاوزها في فئة مشتقة، تُرجع أقرب بادئة معرفة في نطاق مساحة الاسم الحالية لعنوان URI الخاص بمساحة الاسم في C++."
type: docs
weight: 800
url: /ar/cpp/system.xml/xmlwriter/lookupprefix/
---
## XmlWriter::LookupPrefix method


عند تجاوزها في فئة مشتقة، يرجع أقرب بادئة معرفة في نطاق مساحة الأسماء الحالي لعنوان URI الخاص بمساحة الأسماء.

```cpp
virtual String System::Xml::XmlWriter::LookupPrefix(String ns)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| ns | سلسلة | معرف URI للمساحة الاسمية الذي تريد العثور على بادئه. |

### ReturnValue

البادئة المطابقة أو **nullptr** إذا لم يُعثر على عنوان URI لمساحة اسم مطابقة في النطاق الحالي.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
