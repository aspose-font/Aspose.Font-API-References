---
title: "System::Xml::XmlNodeReader::get_Value طريقة"
linktitle: "get_Value"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlNodeReader::get_Value طريقة. تُرجع القيمة النصية للعقدة الحالية في C++."
type: docs
weight: 2100
url: /ar/cpp/system.xml/xmlnodereader/get_value/
---
## XmlNodeReader::get_Value method


يعيد القيمة النصية للعقدة الحالية.

```cpp
String System::Xml::XmlNodeReader::get_Value() override
```


### ReturnValue

القيمة المُرجعة تعتمد على [XmlNodeReader::get_NodeType](../get_nodetype/) للعقدة.
## ملاحظات



الجدول التالي يسرد أنواع العقد التي لها قيمة للإرجاع. جميع أنواع العقد الأخرى تُرجع [String::Empty](../../../system/string/empty/). |||
|-|-|
| نوع العقدة | القيمة |
| Attribute | قيمة السمة. |
| CDATA | محتوى قسم CDATA. |
| Comment | محتوى التعليق. |
| DocumentType | المجموعة الداخلية. |
| ProcessingInstruction | المحتوى الكامل، باستثناء الهدف. |
| SignificantWhitespace | المسافة البيضاء بين العلامات في نموذج محتوى مختلط. |
| Text | محتوى عقدة النص. |
| Whitespace | المسافة البيضاء بين العلامات. |
| XmlDeclaration | محتوى الإعلان. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
