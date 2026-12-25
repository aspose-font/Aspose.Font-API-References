---
title: "طريقة System::Xml::XmlNamespaceManager::LookupPrefix"
linktitle: "LookupPrefix"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNamespaceManager::LookupPrefix. تبحث عن البادئة المعلنة للمساحة الاسمية المحددة في C++."
type: docs
weight: 900
url: /ar/cpp/system.xml/xmlnamespacemanager/lookupprefix/
---
## XmlNamespaceManager::LookupPrefix method


يبحث عن البادئة المعلنة لمساحة الاسم ذات عنوان URI المحدد.

```cpp
String System::Xml::XmlNamespaceManager::LookupPrefix(const String &uri) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| uri | const String\& | المساحة الاسمية التي يجب حلها للبادئة. |

### ReturnValue

البادئة المطابقة. إذا لم توجد بادئة مرتبطة، تُعيد الطريقة [String::Empty](../../../system/string/empty/). إذا تم تمرير قيمة null، يتم إرجاع **nullptr**.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNamespaceManager](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
