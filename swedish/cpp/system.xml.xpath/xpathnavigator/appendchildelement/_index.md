---
title: "System::Xml::XPath::XPathNavigator::AppendChildElement metod"
linktitle: "AppendChildElement"
second_title: "Aspose.Font för C++"
description: "System::Xml::XPath::XPathNavigator::AppendChildElement metod. Skapar ett nytt barn‑elementnod i slutet av listan med barnnoder för den aktuella noden med det angivna namnrymdspräfixet, det lokala namnet och den angivna namnrymd‑URI:n samt med det värde som anges i C++."
type: docs
weight: 200
url: /sv/cpp/system.xml.xpath/xpathnavigator/appendchildelement/
---
## XPathNavigator::AppendChildElement method


Skapar en ny underordnad elementnod i slutet av listan med underordnade noder för den aktuella noden med namnrymdsprefixet, det lokala namnet och namnrymds-URI:n som anges tillsammans med det angivna värdet.

```cpp
virtual void System::Xml::XPath::XPathNavigator::AppendChildElement(String prefix, String localName, String namespaceURI, String value)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| prefix | Sträng | Namnrymdspräfixet för det nya barn‑elementnoden (om något). |
| localName | Sträng | Det lokala namnet för den nya barn‑elementnoden (om något). |
| namespaceURI | String | Namnrymd‑URI:n för den nya barn‑elementnoden (om något). [String::Empty](../../../system/string/empty/) och **nullptr** är ekvivalenta. |
| value | String | Värdet för den nya barn‑elementnoden. Om [String::Empty](../../../system/string/empty/) eller **nullptr** skickas, skapas ett tomt element. |

## Se även

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
