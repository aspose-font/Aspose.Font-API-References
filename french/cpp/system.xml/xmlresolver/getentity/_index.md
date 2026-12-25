---
title: "System::Xml::XmlResolver::GetEntity méthode"
linktitle: "GetEntity"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlResolver::GetEntity méthode. Lorsqu'elle est remplacée dans une classe dérivée, elle associe une URI à un objet contenant la ressource réelle en C++."
type: docs
weight: 100
url: /fr/cpp/system.xml/xmlresolver/getentity/
---
## XmlResolver::GetEntity method


Lorsqu'elle est remplacée dans une classe dérivée, associe un URI à un objet contenant la ressource réelle.

```cpp
virtual SharedPtr<Object> System::Xml::XmlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | L'URI retournée par l'appel à [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../resolveuri/). |
| role | Chaîne | Actuellement non utilisé. |
| ofObjectToReturn | const TypeInfo\& | Le type d'objet à retourner. La version actuelle ne renvoie que des objets Stream. |

### ReturnValue

Un objet stream ou **nullptr** si un type autre que stream est spécifié.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
