---
title: "طريقة System::Xml::XPath::XPathNavigator::GetAttribute"
linktitle: "GetAttribute"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XPath::XPathNavigator::GetAttribute. تُرجع قيمة السمة التي لها الاسم المحلي المحدد ومعرف مساحة الاسم في C++."
type: docs
weight: 3800
url: /ar/cpp/system.xml.xpath/xpathnavigator/getattribute/
---
## XPathNavigator::GetAttribute method


يعيد قيمة السمة ذات الاسم المحلي المحدد وURI مساحة الاسم.

```cpp
virtual String System::Xml::XPath::XPathNavigator::GetAttribute(String localName, String namespaceURI)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| localName | سلسلة | الاسم المحلي للخاصية. **localName** حسّاس لحالة الأحرف. |
| namespaceURI | سلسلة | مسار URI للمساحة الاسمية للخاصية. |

### ReturnValue

[String](../../../system/string/) يحتوي على قيمة الخاصية المحددة؛ [String::Empty](../../../system/string/empty/) إذا لم يتم العثور على خاصية مطابقة، أو إذا لم يكن [XPathNavigator](../) موضعًا على عقدة عنصر.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
