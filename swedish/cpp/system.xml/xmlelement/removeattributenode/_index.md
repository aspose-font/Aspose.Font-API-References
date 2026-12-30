---
title: "System::Xml::XmlElement::RemoveAttributeNode metod"
linktitle: "RemoveAttributeNode"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlElement::RemoveAttributeNode metod. Tar bort den angivna XmlAttribute i C++."
type: docs
weight: 2100
url: /sv/cpp/system.xml/xmlelement/removeattributenode/
---
## XmlElement::RemoveAttributeNode(SharedPtr\<XmlAttribute\>) method


Tar bort den angivna [XmlAttribute](../../xmlattribute/).

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::RemoveAttributeNode(SharedPtr<XmlAttribute> oldAttr)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| oldAttr | SharedPtr\<XmlAttribute\> | Den [XmlAttribute](../../xmlattribute/) nod som ska tas bort. Om det borttagna attributet har ett standardvärde ersätts det omedelbart. |

### ReturnValue

Den borttagna [XmlAttribute](../../xmlattribute/) eller **nullptr** om **oldAttr** inte är en attributnod i [XmlElement](../).

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::RemoveAttributeNode(String, String) method


Tar bort den [XmlAttribute](../../xmlattribute/) som anges av det lokala namnet och namnrymds‑URI:n. (Om det borttagna attributet har ett standardvärde ersätts det omedelbart).

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::RemoveAttributeNode(String localName, String namespaceURI)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| localName | Sträng | Det lokala namnet på attributet. |
| namespaceURI | Sträng | Namnrymds‑URI:n för attributet. |

### ReturnValue

Den borttagna [XmlAttribute](../../xmlattribute/) eller **nullptr** om [XmlElement](../) inte har en matchande attributnod.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
