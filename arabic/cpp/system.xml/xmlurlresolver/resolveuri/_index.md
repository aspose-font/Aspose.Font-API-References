---
title: "System::Xml::XmlUrlResolver::ResolveUri طريقة"
linktitle: "ResolveUri"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlUrlResolver::ResolveUri طريقة. يحل عنوان URI المطلق من عناوين URI الأساسية والفرعية في C++."
type: docs
weight: 300
url: /ar/cpp/system.xml/xmlurlresolver/resolveuri/
---
## XmlUrlResolver::ResolveUri method


يحل المعرف المطلق (URI) من المعرف الأساسي والنسبي.

```cpp
SharedPtr<Uri> System::Xml::XmlUrlResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | عنوان URI الأساسي المستخدم لحل عنوان URI النسبي. |
| relativeUri | سلسلة | عنوان URI المراد حله. يمكن أن يكون عنوان URI مطلقًا أو نسبيًا. إذا كان مطلقًا، فإن هذه القيمة تستبدل قيمة **baseUri** فعليًا. إذا كان نسبيًا، فإنه يُدمج مع **baseUri** لتكوين عنوان URI مطلق. |

### ReturnValue

عنوان URI المطلق، أو **nullptr** إذا تعذر حل عنوان URI النسبي.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlUrlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
