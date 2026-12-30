---
title: "طريقة System::Xml::XmlNamespaceManager::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNamespaceManager::LookupNamespace. تُرجع معرف URI لمساحة الاسم للبادئة المحددة في C++."
type: docs
weight: 800
url: /ar/cpp/system.xml/xmlnamespacemanager/lookupnamespace/
---
## XmlNamespaceManager::LookupNamespace method


يعيد عنوان URI لمساحة الاسم للبادئة المحددة.

```cpp
String System::Xml::XmlNamespaceManager::LookupNamespace(const String &prefix) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prefix | const String\& | البادئة التي تريد حل معرف URI لمساحة اسمها. لمطابقة مساحة الاسم الافتراضية، مرّر [String::Empty](../../../system/string/empty/). |

### ReturnValue

معرف URI لمساحة الاسم لـ **prefix** أو **nullptr** إذا لم توجد مساحة اسم مُربطة. السلسلة المُرجعة مُذرة. لمزيد من المعلومات حول السلاسل المُذرة، راجع فئة [XmlNameTable](../../xmlnametable/).

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNamespaceManager](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
