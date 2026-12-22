---
title: "System::Xml::Xsl::XsltArgumentList::RemoveParam method"
linktitle: "RemoveParam"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Xsl::XsltArgumentList::RemoveParam method. يزيل المعامل من XsltArgumentList في C++."
type: docs
weight: 800
url: /ar/cpp/system.xml.xsl/xsltargumentlist/removeparam/
---
## XsltArgumentList::RemoveParam method


يزيل المعامل من [XsltArgumentList](../).

```cpp
SharedPtr<Object> System::Xml::Xsl::XsltArgumentList::RemoveParam(const String &name, const String &namespaceUri)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| name | const String\& | اسم المعامل الذي سيتم إزالته. لا يتحقق [XsltArgumentList](../) من صحة الاسم الممرَّر كاسم محلي صالح؛ ومع ذلك، لا يمكن أن يكون الاسم **nullptr**. |
| namespaceUri | const String\& | معرف URI للمساحة الاسمية للمعامل الذي سيتم إزالته. |

### ReturnValue

كائن المعامل أو **nullptr** إذا لم يتم العثور عليه.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XsltArgumentList](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
