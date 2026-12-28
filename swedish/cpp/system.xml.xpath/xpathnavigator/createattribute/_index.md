---
title: "System::Xml::XPath::XPathNavigator::CreateAttribute metod"
linktitle: "CreateAttribute"
second_title: "Aspose.Font för C++"
description: "System::Xml::XPath::XPathNavigator::CreateAttribute metod. Skapar en attributnod på det aktuella elementet med namnrymdsprefix, lokalt namn och namnrymds-URI som anges med värdet i C++."
type: docs
weight: 700
url: /sv/cpp/system.xml.xpath/xpathnavigator/createattribute/
---
## XPathNavigator::CreateAttribute method


Skapar ett attributnod på den aktuella elementnoden med namnrymdsprefixet, det lokala namnet och namnrymds-URI:n som anges tillsammans med det angivna värdet.

```cpp
virtual void System::Xml::XPath::XPathNavigator::CreateAttribute(String prefix, String localName, String namespaceURI, String value)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| prefix | Sträng | Namnrymdsprefixet för den nya attributnoden (om något). |
| localName | String | Det lokala namnet på det nya attributnoden som inte kan vara [String::Empty](../../../system/string/empty/) eller **nullptr**. |
| namespaceURI | Sträng | Namespace-URI för den nya attributnoden (om någon). |
| value | String | Värdet på den nya attributnoden. Om [String::Empty](../../../system/string/empty/) eller **nullptr** skickas, skapas en tom attributnod. |

## Se även

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
