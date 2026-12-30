---
title: "System::Xml::XPath::XPathNavigator::LookupNamespace method"
linktitle: "LookupNamespace"
second_title: "Aspose.Font per C++"
description: "System::Xml::XPath::XPathNavigator::LookupNamespace method. Restituisce l'URI dello spazio dei nomi per il prefisso specificato in C++."
type: docs
weight: 4700
url: /it/cpp/system.xml.xpath/xpathnavigator/lookupnamespace/
---
## XPathNavigator::LookupNamespace method


Restituisce l'URI dello spazio dei nomi per il prefisso specificato.

```cpp
String System::Xml::XPath::XPathNavigator::LookupNamespace(const String &prefix) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| prefix | const String\& | Il prefisso il cui URI dello spazio dei nomi desideri risolvere. Per corrispondere allo spazio dei nomi predefinito, passa [String::Empty](../../../system/string/empty/). |

### ReturnValue

Una [String](../../../system/string/) che contiene l'URI dello spazio dei nomi assegnato al prefisso dello spazio dei nomi specificato; **nullptr** se nessun URI è assegnato al prefisso specificato. La [String](../../../system/string/) restituita è atomizzata.

## Vedi anche

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
