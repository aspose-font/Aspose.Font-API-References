---
title: "System::Xml::Schema::XmlAtomicValue::ValueAs metod"
linktitle: "ValueAs"
second_title: "Aspose.Font för C++"
description: "System::Xml::Schema::XmlAtomicValue::ValueAs metod. Returnerar det validerade XML-elementets eller attributets värde som den typ som anges med hjälp av IXmlNamespaceResolver-objektet som specificerats för att lösa namnrymdsprefix i C++."
type: docs
weight: 1300
url: /sv/cpp/system.xml.schema/xmlatomicvalue/valueas/
---
## XmlAtomicValue::ValueAs method


Returnerar det validerade XML-elementets eller attributets värde som den typ som anges med hjälp av [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) objektet som specificerats för att lösa namnrymdsprefix.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlAtomicValue::ValueAs(const TypeInfo &type, SharedPtr<IXmlNamespaceResolver> nsResolver) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| typ | const TypeInfo\& | Typen som det validerade XML-elementets eller attributets värde ska returneras som. |
| nsResolver | SharedPtr\<IXmlNamespaceResolver\> | [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) objektet som används för att lösa namnrymdsprefix. |

### ReturnValue

Värdet av det validerade XML-elementet eller attributet i den begärda typen.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XmlAtomicValue](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
