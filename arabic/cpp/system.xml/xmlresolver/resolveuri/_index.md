---
title: "طريقة System::Xml::XmlResolver::ResolveUri"
linktitle: "ResolveUri"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlResolver::ResolveUri. عند تجاوزها في فئة مشتقة، تقوم بحل URI المطلق من URI الأساسي والنسبي في C++."
type: docs
weight: 200
url: /ar/cpp/system.xml/xmlresolver/resolveuri/
---
## XmlResolver::ResolveUri method


عند تجاوزها في فئة مشتقة، تحل الـ URI المطلق من الـ URI الأساسي والنسبي.

```cpp
virtual SharedPtr<Uri> System::Xml::XmlResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | عنوان URI الأساسي المستخدم لحل عنوان URI النسبي. |
| relativeUri | سلسلة | عنوان URI المراد حله. يمكن أن يكون عنوان URI مطلقًا أو نسبيًا. إذا كان مطلقًا، فإن هذه القيمة تستبدل قيمة **baseUri** فعليًا. إذا كان نسبيًا، فإنه يُدمج مع **baseUri** لتكوين عنوان URI مطلق. |

### ReturnValue

معرف URI المطلق أو **nullptr** إذا تعذر حل URI النسبي.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
