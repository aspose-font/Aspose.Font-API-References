---
title: "System::Xml::XmlNode::get_LocalName method"
linktitle: "get_LocalName"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlNode::get_LocalName method. Returnerar det lokala namnet på noden när den åsidosätts i en avledd klass i C++."
type: docs
weight: 1400
url: /sv/cpp/system.xml/xmlnode/get_localname/
---
## XmlNode::get_LocalName method


Returnerar det lokala namnet på noden när den åsidosätts i en avledd klass.

```cpp
virtual String System::Xml::XmlNode::get_LocalName()=0
```


### ReturnValue

Namnet på noden med prefixet borttaget. Till exempel är **LocalName** **book** för elementet **<bk:book>**.
## Anmärkningar



Namnet som returneras beror på [XmlNode::get_NodeType](../get_nodetype/) för noden: |||
|-|-|
| Typ | Namn |
| Attribute | Det lokala namnet på attributet. |
| CDATA | #cdata-section |
| Comment | #comment |
| Dokument | #document |
| Dokumentfragment | #document-fragment |
| Dokumenttyp | Dokumenttypens namn. |
| Element | Det lokala namnet på elementet. |
| Entity | Namnet på entiteten. |
| EntityReference | Namnet på den refererade entiteten. |
| Notation | Notationens namn. |
| ProcessingInstruction | Målet för bearbetningsinstruktionen. |
| Text | #text |
| Blanksteg | #whitespace |
| SignificantWhitespace | #significant-whitespace |
| XmlDeclaration | #xml-declaration |

## Se även

* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
