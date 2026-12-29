---
title: "System::Xml::XmlResolver::GetEntity طريقة"
linktitle: "GetEntity"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlResolver::GetEntity طريقة. عند تجاوزها في فئة مشتقة، تقوم بربط URI بكائن يحتوي على المورد الفعلي في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml/xmlresolver/getentity/
---
## XmlResolver::GetEntity method


عند تجاوزها في فئة مشتقة، تقوم بربط URI بكائن يحتوي على المورد الفعلي.

```cpp
virtual SharedPtr<Object> System::Xml::XmlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | URI الذي تم إرجاعه من استدعاء [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../resolveuri/). |
| دور | سلسلة | غير مستخدم حاليًا. |
| ofObjectToReturn | const TypeInfo\& | نوع الكائن المراد إرجاعه. الإصدار الحالي يُعيد فقط كائنات Stream. |

### ReturnValue

كائن تدفق أو **nullptr** إذا تم تحديد نوع غير التدفق.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
