---
title: "Metodo System::Xml::XmlNodeChangedEventArgs::get_OldValue"
linktitle: "get_OldValue"
second_title: "Aspose.Font per C++"
description: "Metodo System::Xml::XmlNodeChangedEventArgs::get_OldValue. Restituisce il valore originale del nodo in C++."
type: docs
weight: 700
url: /it/cpp/system.xml/xmlnodechangedeventargs/get_oldvalue/
---
## XmlNodeChangedEventArgs::get_OldValue method


Restituisce il valore originale del nodo.

```cpp
String System::Xml::XmlNodeChangedEventArgs::get_OldValue()
```


### ReturnValue

Il valore originale del nodo. Questo metodo restituisce **nullptr** se il nodo non è né un attributo né un nodo di testo, o se il nodo è in fase di inserimento. Se chiamato in un evento [XmlDocument::NodeChanging](../../xmldocument/nodechanging/), **get_OldValue** restituisce il valore corrente del nodo che verrà sostituito se la modifica ha successo. Se chiamato in un evento [XmlDocument::NodeChanged](../../xmldocument/nodechanged/), **get_OldValue** restituisce il valore del nodo precedente alla modifica.

## Vedi anche

* Class [String](../../../system/string/)
* Class [XmlNodeChangedEventArgs](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
