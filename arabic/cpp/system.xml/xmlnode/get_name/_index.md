---
title: "طريقة System::Xml::XmlNode::get_Name"
linktitle: "get_Name"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNode::get_Name. تُعيد الاسم المؤهل للعقدة عندما يتم تجاوزها في فئة مشتقة في C++."
type: docs
weight: 1500
url: /ar/cpp/system.xml/xmlnode/get_name/
---
## XmlNode::get_Name method


يعيد الاسم المؤهل للعقدة، عند تجاوزها في فئة مشتقة.

```cpp
virtual String System::Xml::XmlNode::get_Name()=0
```


### ReturnValue

الاسم المؤهل للعقدة.
## ملاحظات



الاسم المعاد يعتمد على [XmlNode::get_NodeType](../get_nodetype/) للعقدة: |||
|-|-|
| نوع | الاسم |
| Attribute | الاسم المؤهل للسمة. |
| CDATA | #cdata-section |
| Comment | #comment |
| مستند | #document |
| DocumentFragment | #document-fragment |
| DocumentType | اسم نوع المستند. |
| Element | الاسم المؤهل للعنصر. |
| Entity | اسم الكيان. |
| EntityReference | اسم الكيان المشار إليه. |
| Notation | اسم الترميز. |
| ProcessingInstruction | هدف تعليمات المعالجة. |
| Text | #text |
| Whitespace | #whitespace |
| SignificantWhitespace | #significant-whitespace |
| XmlDeclaration | #xml-declaration |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
