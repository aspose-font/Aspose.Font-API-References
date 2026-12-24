---
title: "System::Xml::XmlElement::GetAttributeNode méthode"
linktitle: "GetAttributeNode"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlElement::GetAttributeNode méthode. Retourne le XmlAttribute avec le nom local spécifié et l'URI d'espace de noms en C++."
type: docs
weight: 1400
url: /fr/cpp/system.xml/xmlelement/getattributenode/
---
## XmlElement::GetAttributeNode(String, String) method


Retourne le [XmlAttribute](../../xmlattribute/) avec le nom local spécifié et l'URI d'espace de noms.

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::GetAttributeNode(String localName, String namespaceURI)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| localName | Chaîne | Le nom local de l'attribut. |
| namespaceURI | Chaîne | L'URI d'espace de noms de l'attribut. |

### ReturnValue

Le [XmlAttribute](../../xmlattribute/) spécifié ou **nullptr** si aucun attribut correspondant n'a été trouvé.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::GetAttributeNode(String) method


Retourne le [XmlAttribute](../../xmlattribute/) avec le nom spécifié.

```cpp
virtual SharedPtr<XmlAttribute> System::Xml::XmlElement::GetAttributeNode(String name)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| nom | Chaîne | Le nom de l'attribut à récupérer. Il s'agit d'un nom qualifié. Il est comparé à la valeur **get_Name** du nœud correspondant. |

### ReturnValue

Le [XmlAttribute](../../xmlattribute/) spécifié ou **nullptr** si aucun attribut correspondant n'a été trouvé.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlAttribute](../../xmlattribute/)
* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
