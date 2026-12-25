---
title: "System::Xml::XmlElement::SetAttributeNode méthode"
linktitle: "SetAttributeNode"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlElement::SetAttributeNode méthode. Ajoute le XmlAttribute spécifié en C++."
type: docs
weight: 2700
url: /fr/cpp/system.xml/xmlelement/setattributenode/
---
## XmlElement::SetAttributeNode(SharedPtr\<XmlAttribute\>) method


Ajoute le [XmlAttribute](../../xmlattribute/) spécifié.

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::SetAttributeNode(SharedPtr<XmlAttribute> newAttr)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| newAttr | SharedPtr\<XmlAttribute\> | Le nœud [XmlAttribute](../../xmlattribute/) à ajouter à la collection d'attributs pour cet élément. |

### ReturnValue

Si l'attribut remplace un attribut existant portant le même nom, l'ancien [XmlAttribute](../../xmlattribute/) est renvoyé ; sinon, **nullptr** est renvoyé.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::SetAttributeNode(String, String) method


Ajoute le [XmlAttribute](../../xmlattribute/) spécifié.

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::SetAttributeNode(String localName, String namespaceURI)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| localName | Chaîne | Le nom local de l'attribut. |
| namespaceURI | Chaîne | L'URI d'espace de noms de l'attribut. |

### ReturnValue

Le [XmlAttribute](../../xmlattribute/) à ajouter.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
