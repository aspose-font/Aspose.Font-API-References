---
title: "System::Xml::XmlReader::MoveToContent metod"
linktitle: "MoveToContent"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlReader::MoveToContent metod. Kontrollerar om den aktuella noden är en innehållsnod (icke‑blankstegstext, CDATA, Element, EndElement, EntityReference eller EndEntity). Om noden inte är en innehållsnod hoppar läsaren fram till nästa innehållsnod eller filens slut. Den hoppar över noder av följande typ: ProcessingInstruction, DocumentType, Comment, Whitespace eller SignificantWhitespace i C++."
type: docs
weight: 3300
url: /sv/cpp/system.xml/xmlreader/movetocontent/
---
## XmlReader::MoveToContent method


Kontrollerar om den aktuella noden är en innehållsnod (icke‑blankstegstext, **CDATA**, **Element**, **EndElement**, **EntityReference** eller **EndEntity**). Om noden inte är en innehållsnod hoppar läsaren fram till nästa innehållsnod eller filslut. Den hoppar över noder av följande typ: **ProcessingInstruction**, **DocumentType**, **Comment**, **Whitespace** eller **SignificantWhitespace**.

```cpp
virtual XmlNodeType System::Xml::XmlReader::MoveToContent()
```


### ReturnValue

Värdet för [XmlReader::get_NodeType](../get_nodetype/) för den aktuella noden som hittas av metoden eller [XmlNodeType::None](../../xmlnodetype/) om läsaren har nått slutet på inmatningsströmmen.

## Se även

* Enum [XmlNodeType](../../xmlnodetype/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
