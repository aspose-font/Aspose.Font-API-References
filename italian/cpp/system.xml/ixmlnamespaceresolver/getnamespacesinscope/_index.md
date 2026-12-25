---
title: "System::Xml::IXmlNamespaceResolver::GetNamespacesInScope metodo"
linktitle: "GetNamespacesInScope"
second_title: "Aspose.Font per C++"
description: "System::Xml::IXmlNamespaceResolver::GetNamespacesInScope metodo. Restituisce una raccolta di mappature prefisso-spazio dei nomi definite che sono attualmente in ambito in C++."
type: docs
weight: 100
url: /it/cpp/system.xml/ixmlnamespaceresolver/getnamespacesinscope/
---
## IXmlNamespaceResolver::GetNamespacesInScope method


Restituisce una collezione di mappature prefisso-namespace definite che sono attualmente nel contesto.

```cpp
virtual SharedPtr<Collections::Generic::IDictionary<String, String>> System::Xml::IXmlNamespaceResolver::GetNamespacesInScope(XmlNamespaceScope scope)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| scope | XmlNamespaceScope | Un valore [XmlNamespaceScope](../../xmlnamespacescope/) che specifica il tipo di nodi namespace da restituire. |

### ReturnValue

Una raccolta IDictionary che contiene gli spazi dei nomi attualmente in ambito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [String](../../../system/string/)
* Enum [XmlNamespaceScope](../../xmlnamespacescope/)
* Class [IXmlNamespaceResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
