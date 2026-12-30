---
title: "System::Xml::XmlWriter::WriteDocType طريقة"
linktitle: "WriteDocType"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlWriter::WriteDocType طريقة. عند تجاوزها في فئة مشتقة، تكتب إعلان DOCTYPE بالاسم المحدد والسمات الاختيارية في C++."
type: docs
weight: 1700
url: /ar/cpp/system.xml/xmlwriter/writedoctype/
---
## XmlWriter::WriteDocType method


عند تجاوزها في فئة مشتقة، يكتب إعلان DOCTYPE بالاسم المحدد والسمات الاختيارية.

```cpp
virtual void System::Xml::XmlWriter::WriteDocType(const String &name, const String &pubid, const String &sysid, const String &subset)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | const String\& | اسم DOCTYPE. يجب أن لا يكون فارغًا. |
| pubid | const String\& | إذا لم يكن فارغًا، فإنه يكتب أيضًا PUBLIC "pubid" "sysid" حيث يتم استبدال **pubid** و **sysid** بقيمة الوسائط المعطاة. |
| sysid | const String\& | إذا كان **pubid** هو **nullptr** و **sysid** غير فارغ، فإنه يكتب SYSTEM \"sysid\" حيث يتم استبدال **sysid** بقيمة هذا الوسيط. |
| subset | const String\& | إذا لم يكن فارغًا، فإنه يكتب [subset] حيث يتم استبدال subset بقيمة هذا الوسيط. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
