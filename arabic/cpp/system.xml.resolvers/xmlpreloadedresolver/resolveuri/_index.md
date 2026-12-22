---
title: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri طريقة"
linktitle: "ResolveUri"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri طريقة. تُحلّ الـ URI المطلق من الـ URI الأساسي والنسبي في C++."
type: docs
weight: 600
url: /ar/cpp/system.xml.resolvers/xmlpreloadedresolver/resolveuri/
---
## XmlPreloadedResolver::ResolveUri method


يحل المعرف المطلق (URI) من المعرف الأساسي والنسبي.

```cpp
SharedPtr<Uri> System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | عنوان URI الأساسي المستخدم لحل عنوان URI النسبي. |
| relativeUri | سلسلة | عنوان URI المراد حله. يمكن أن يكون عنوان URI مطلقًا أو نسبيًا. إذا كان مطلقًا، فإن هذه القيمة تستبدل قيمة **baseUri** فعليًا. إذا كان نسبيًا، فإنه يُدمج مع **baseUri** لتكوين عنوان URI مطلق. |

### ReturnValue

الـ [Uri](../../../system/uri/) الذي يمثل الـ URI المطلق أو **nullptr** إذا تعذر حل الـ URI النسبي.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlPreloadedResolver](../)
* Namespace [System::Xml::Resolvers](../../)
* Library [Aspose.Font for C++](../../../)
