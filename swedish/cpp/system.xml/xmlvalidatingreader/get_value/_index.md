---
title: "System::Xml::XmlValidatingReader::get_Value method"
linktitle: "get_Value"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlValidatingReader::get_Value method. Returnerar textvärdet för den aktuella noden i C++."
type: docs
weight: 2900
url: /sv/cpp/system.xml/xmlvalidatingreader/get_value/
---
## XmlValidatingReader::get_Value method


Returnerar textvärdet för den aktuella noden.

```cpp
String System::Xml::XmlValidatingReader::get_Value() override
```


### ReturnValue

Det returnerade värdet beror på XmlValidatingReader::NodeType för noden.
## Anmärkningar



Följande tabell listar nodtyper som har ett värde att returnera. Alla andra nodtyper returnerar [String::Empty](../../../system/string/empty/). |||
|-|-|
| Nodtyp | Värde |
| Attribute | Värdet på attributet. |
| CDATA | Innehållet i CDATA‑sektionen. |
| Comment | Innehållet i kommentaren. |
| Dokumenttyp | Den interna delmängden. |
| ProcessingInstruction | Hela innehållet, exklusive målet. |
| SignificantWhitespace | Det vita utrymmet mellan markup i en blandad innehållsmodell. |
| Text | Innehållet i textnoden. |
| Blanksteg | Det vita utrymmet mellan markup. |
| XmlDeclaration | Innehållet i deklarationen. |

## Se även

* Class [String](../../../system/string/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
