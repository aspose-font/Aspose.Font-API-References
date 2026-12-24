---
title: "System::Xml::XmlReader::get_Value méthode"
linktitle: "get_Value"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlReader::get_Value méthode. Lorsqu'elle est remplacée dans une classe dérivée, obtient la valeur texte du nœud actuel en C++."
type: docs
weight: 2400
url: /fr/cpp/system.xml/xmlreader/get_value/
---
## XmlReader::get_Value method


Lorsqu'il est remplacé dans une classe dérivée, obtient la valeur texte du nœud actuel.

```cpp
virtual String System::Xml::XmlReader::get_Value()=0
```


### ReturnValue

La valeur renvoyée dépend de la valeur [XmlReader::get_NodeType](../get_nodetype/) du nœud.
## Remarques



Le tableau suivant répertorie les types de nœuds qui ont une valeur à retourner. Tous les autres types de nœuds retournent [String::Empty](../../../system/string/empty/). |||
|-|-|
| Type de nœud | Valeur |
| Attribute | La valeur de l'attribut. |
| CDATA | Le contenu de la section CDATA. |
| Comment | Le contenu du commentaire. |
| DocumentType | Le sous-ensemble interne. |
| ProcessingInstruction | L'intégralité du contenu, à l'exclusion de la cible. |
| SignificantWhitespace | L'espace blanc entre les balises dans un modèle de contenu mixte. |
| Text | Le contenu du nœud texte. |
| Whitespace | L'espace blanc entre les balises. |
| XmlDeclaration | Le contenu de la déclaration. |

## Voir aussi

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
