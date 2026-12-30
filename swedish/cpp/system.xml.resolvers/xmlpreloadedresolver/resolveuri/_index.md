---
title: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri metod"
linktitle: "ResolveUri"
second_title: "Aspose.Font för C++"
description: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri method. Löser den absoluta URI:n från bas- och relativa URI:er i C++."
type: docs
weight: 600
url: /sv/cpp/system.xml.resolvers/xmlpreloadedresolver/resolveuri/
---
## XmlPreloadedResolver::ResolveUri method


Löser den absoluta URI:n från bas- och relativa URI:er.

```cpp
SharedPtr<Uri> System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | Den bas-URI som används för att lösa den relativa URI:n. |
| relativeUri | Sträng | URI:n att lösa. URI:n kan vara absolut eller relativ. Om absolut ersätter detta värde effektivt **baseUri**-värdet. Om relativ kombineras den med **baseUri** för att skapa en absolut URI. |

### ReturnValue

Den [Uri](../../../system/uri/) som representerar den absoluta URI:n eller **nullptr** om den relativa URI:n inte kan lösas upp.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlPreloadedResolver](../)
* Namespace [System::Xml::Resolvers](../../)
* Library [Aspose.Font for C++](../../../)
