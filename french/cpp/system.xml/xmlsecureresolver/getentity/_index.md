---
title: "System::Xml::XmlSecureResolver::GetEntity méthode"
linktitle: "GetEntity"
second_title: "Aspose.Font pour C++"
description: "System::Xml::XmlSecureResolver::GetEntity méthode. Associe un URI à un objet contenant la ressource réelle en C++."
type: docs
weight: 200
url: /fr/cpp/system.xml/xmlsecureresolver/getentity/
---
## XmlSecureResolver::GetEntity method


Mappe un URI à un objet contenant la ressource réelle.

```cpp
SharedPtr<Object> System::Xml::XmlSecureResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | L'URI qui est retourné par l'appel de [XmlSecureResolver::ResolveUri(SharedPtr<Uri>, String)](../resolveuri/). |
| role | Chaîne | Actuellement non utilisé. |
| ofObjectToReturn | const TypeInfo\& | Le type d'objet à retourner. La version actuelle ne renvoie que des objets Stream. |

### ReturnValue

Le flux retourné en appelant **GetEntity** sur le [XmlResolver](../../xmlresolver/) sous-jacent. Si un type autre que Stream est spécifié, la méthode renvoie **nullptr**.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlSecureResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
