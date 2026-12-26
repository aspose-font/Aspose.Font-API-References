---
title: "System::Xml::XmlNode::get_Name метод"
linktitle: "get_Name"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlNode::get_Name метод. Возвращает квалифицированное имя узла, когда переопределено в производном классе в C++."
type: docs
weight: 1500
url: /ru/cpp/system.xml/xmlnode/get_name/
---
## XmlNode::get_Name method


Возвращает квалифицированное имя узла, когда переопределяется в производном классе.

```cpp
virtual String System::Xml::XmlNode::get_Name()=0
```


### ReturnValue

Квалифицированное имя узла.
## Примечания



Возвращаемое имя зависит от [XmlNode::get_NodeType](../get_nodetype/) узла: |||
|-|-|
| Тип | Имя |
| Attribute | Полное имя атрибута. |
| CDATA | #cdata-section |
| Comment | #comment |
| Document | #document |
| DocumentFragment | #document-fragment |
| DocumentType | Имя типа документа. |
| Element | Квалифицированное имя элемента. |
| Entity | Имя сущности. |
| EntityReference | Имя ссылочной сущности. |
| Notation | Имя нотации. |
| ProcessingInstruction | Цель инструкций обработки. |
| Text | #text |
| Whitespace | #whitespace |
| SignificantWhitespace | #significant-whitespace |
| XmlDeclaration | #xml-declaration |

## См. также

* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
