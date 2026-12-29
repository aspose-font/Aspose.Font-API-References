---
title: "System::Xml::XmlReader::ReadToNextSibling metodo"
linktitle: "ReadToNextSibling"
second_title: "Aspose.Font per C++"
description: "System::Xml::XmlReader::ReadToNextSibling metodo. Avanza l'XmlReader al prossimo elemento fratello con il nome locale e l'URI dello spazio dei nomi specificati in C++."
type: docs
weight: 7300
url: /it/cpp/system.xml/xmlreader/readtonextsibling/
---
## XmlReader::ReadToNextSibling(String, String) method


Avanza il [XmlReader](../) al prossimo elemento fratello con il nome locale e l'URI dello spazio dei nomi specificati.

```cpp
virtual bool System::Xml::XmlReader::ReadToNextSibling(String localName, String namespaceURI)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| localName | Stringa | Il nome locale dell'elemento fratello a cui desideri spostarti. |
| namespaceURI | Stringa | L'URI dello spazio dei nomi dell'elemento fratello a cui desideri spostarti. |

### ReturnValue

**true** if a matching sibling element is found; otherwise, **false**. If a matching sibling element is not found, the [XmlReader](../) is positioned on the end tag ([XmlReader::get_NodeType](../get_nodetype/) value is [XmlNodeType::EndElement](../../xmlnodetype/)) of the parent element.

## Vedi anche

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadToNextSibling(String) method


Avanza il [XmlReader](../) al prossimo elemento fratello con il nome qualificato specificato.

```cpp
virtual bool System::Xml::XmlReader::ReadToNextSibling(String name)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | Stringa | Il nome qualificato dell'elemento fratello a cui desideri spostarti. |

### ReturnValue

**true** if a matching sibling element is found; otherwise **false**. If a matching sibling element is not found, the [XmlReader](../) is positioned on the end tag ([XmlReader::get_NodeType](../get_nodetype/) value is [XmlNodeType::EndElement](../../xmlnodetype/)) of the parent element.

## Vedi anche

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
