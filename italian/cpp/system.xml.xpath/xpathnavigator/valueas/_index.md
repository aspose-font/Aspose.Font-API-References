---
title: "Metodo System::Xml::XPath::XPathNavigator::ValueAs"
linktitle: "ValueAs"
second_title: "Aspose.Font per C++"
description: "Metodo System::Xml::XPath::XPathNavigator::ValueAs. Restituisce il valore del nodo corrente come il Tipo specificato, utilizzando l'oggetto IXmlNamespaceResolver specificato per risolvere i prefissi di namespace in C++."
type: docs
weight: 8100
url: /it/cpp/system.xml.xpath/xpathnavigator/valueas/
---
## XPathNavigator::ValueAs method


Restituisce il valore del nodo corrente come il Tipo specificato, utilizzando l'oggetto [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) specificato per risolvere i prefissi di namespace.

```cpp
SharedPtr<Object> System::Xml::XPath::XPathNavigator::ValueAs(const TypeInfo &returnType, SharedPtr<IXmlNamespaceResolver> nsResolver) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| returnType | const TypeInfo\& | Il Tipo con cui restituire il valore del nodo corrente. |
| nsResolver | SharedPtr\<IXmlNamespaceResolver\> | L'oggetto [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) usato per risolvere i prefissi di namespace. |

### ReturnValue

Il valore del nodo corrente come il Tipo richiesto.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
