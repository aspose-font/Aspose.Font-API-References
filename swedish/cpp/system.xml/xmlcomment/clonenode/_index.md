---
title: "System::Xml::XmlComment::CloneNode metod"
linktitle: "CloneNode"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlComment::CloneNode metod. Skapar en dubblett av denna nod i C++."
type: docs
weight: 100
url: /sv/cpp/system.xml/xmlcomment/clonenode/
---
## XmlComment::CloneNode method


Skapar en duplicering av denna nod.

```cpp
SharedPtr<XmlNode> System::Xml::XmlComment::CloneNode(bool deep) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| djup | bool | **true** för att rekursivt klona delträdet under den angivna noden; **false** för att bara klona själva noden. Eftersom kommentarsnoder inte har barn, inkluderar den klonade noden alltid textinnehållet, oavsett parameterinställning. |

### ReturnValue

Den klonade noden.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlComment](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
