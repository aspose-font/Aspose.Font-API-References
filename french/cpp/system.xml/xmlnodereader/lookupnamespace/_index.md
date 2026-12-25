---
title: "Méthode System::Xml::XmlNodeReader::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Xml::XmlNodeReader::LookupNamespace. Résout un préfixe d'espace de noms dans la portée de l'élément actuel en C++."
type: docs
weight: 2500
url: /fr/cpp/system.xml/xmlnodereader/lookupnamespace/
---
## XmlNodeReader::LookupNamespace method


Résout un préfixe d'espace de noms dans la portée de l'élément actuel.

```cpp
String System::Xml::XmlNodeReader::LookupNamespace(const String &prefix) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| prefix | const String\& | Le préfixe dont vous souhaitez résoudre l'URI d'espace de noms. Pour correspondre à l'espace de noms par défaut, passez une chaîne vide. Cette chaîne n'a pas besoin d'être atomisée. |

### ReturnValue

L'URI d'espace de noms auquel le préfixe correspond ou **nullptr** si aucun préfixe correspondant n'est trouvé.

## Voir aussi

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
