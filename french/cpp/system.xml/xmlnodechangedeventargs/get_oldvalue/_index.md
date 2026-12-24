---
title: "System::Xml::XmlNodeChangedEventArgs::get_OldValue méthode"
linktitle: "get_OldValue"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlNodeChangedEventArgs::get_OldValue méthode. Retourne la valeur originale du nœud en C++."
type: docs
weight: 700
url: /fr/cpp/system.xml/xmlnodechangedeventargs/get_oldvalue/
---
## XmlNodeChangedEventArgs::get_OldValue method


Renvoie la valeur originale du nœud.

```cpp
String System::Xml::XmlNodeChangedEventArgs::get_OldValue()
```


### ReturnValue

La valeur originale du nœud. Cette méthode renvoie **nullptr** si le nœud n’est ni un attribut ni un nœud texte, ou si le nœud est en cours d’insertion. Si elle est appelée dans un événement [XmlDocument::NodeChanging](../../xmldocument/nodechanging/), **get_OldValue** renvoie la valeur actuelle du nœud qui sera remplacée si le changement réussit. Si elle est appelée dans un événement [XmlDocument::NodeChanged](../../xmldocument/nodechanged/), **get_OldValue** renvoie la valeur du nœud avant le changement.

## Voir aussi

* Class [String](../../../system/string/)
* Class [XmlNodeChangedEventArgs](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
