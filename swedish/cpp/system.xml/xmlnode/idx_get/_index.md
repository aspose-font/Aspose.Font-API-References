---
title: "System::Xml::XmlNode::idx_get method"
linktitle: "idx_get"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlNode::idx_get method. Returnerar det första barnelementet med de angivna XmlNode::get_LocalName‑ och XmlNode::get_NamespaceURI‑värdena i C++."
type: docs
weight: 3000
url: /sv/cpp/system.xml/xmlnode/idx_get/
---
## XmlNode::idx_get(String, String) method


Returnerar det första barnelementet med de angivna [XmlNode::get_LocalName](../get_localname/) och [XmlNode::get_NamespaceURI](../get_namespaceuri/) värdena.

```cpp
virtual SharedPtr<XmlElement> System::Xml::XmlNode::idx_get(String localname, String ns)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| localname | Sträng | Det lokala namnet på elementet. |
| ns | Sträng | Namnrymdens URI för elementet. |

### ReturnValue

Det första [XmlElement](../../xmlelement/) med matchande **localname** och **ns**. Det returnerar **nullptr** om ingen matchning finns.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlElement](../../xmlelement/)
* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlNode::idx_get(String) method


Returnerar det första barnelementet med den angivna [XmlNode::get_Name](../get_name/).

```cpp
virtual SharedPtr<XmlElement> System::Xml::XmlNode::idx_get(String name)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | Sträng | Det kvalificerade namnet på elementet som ska hämtas. |

### ReturnValue

Det första [XmlElement](../../xmlelement/) som matchar det angivna namnet. Det returnerar **nullptr** om ingen matchning finns.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlElement](../../xmlelement/)
* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
