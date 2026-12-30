---
title: "Méthode System::Xml::XPath::XPathNavigator::ValueAs"
linktitle: "ValueAs"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Xml::XPath::XPathNavigator::ValueAs. Renvoie la valeur du nœud actuel comme le Type spécifié, en utilisant l'objet IXmlNamespaceResolver spécifié pour résoudre les préfixes d'espace de noms en C++."
type: docs
weight: 8100
url: /fr/cpp/system.xml.xpath/xpathnavigator/valueas/
---
## XPathNavigator::ValueAs method


Renvoie la valeur du nœud actuel comme le Type spécifié, en utilisant l'objet [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) spécifié pour résoudre les préfixes d'espace de noms.

```cpp
SharedPtr<Object> System::Xml::XPath::XPathNavigator::ValueAs(const TypeInfo &returnType, SharedPtr<IXmlNamespaceResolver> nsResolver) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| returnType | const TypeInfo\& | Le Type auquel renvoyer la valeur du nœud actuel. |
| nsResolver | SharedPtr\<IXmlNamespaceResolver\> | L'objet [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) utilisé pour résoudre les préfixes d'espace de noms. |

### ReturnValue

La valeur du nœud actuel en tant que Type demandé.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
