---
title: "System::Xml::XmlResolver::ResolveUri metod"
linktitle: "ResolveUri"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlResolver::ResolveUri metod. När den åsidosätts i en avledd klass, löser den den absoluta URI:n från bas‑ och relativa URI:er i C++."
type: docs
weight: 200
url: /sv/cpp/system.xml/xmlresolver/resolveuri/
---
## XmlResolver::ResolveUri method


När den åsidosätts i en avledd klass, löser den upp den absoluta URI:n från bas- och relativa URI:er.

```cpp
virtual SharedPtr<Uri> System::Xml::XmlResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | Den bas-URI som används för att lösa den relativa URI:n. |
| relativeUri | Sträng | URI:n att lösa. URI:n kan vara absolut eller relativ. Om absolut ersätter detta värde effektivt **baseUri**-värdet. Om relativ kombineras den med **baseUri** för att skapa en absolut URI. |

### ReturnValue

Den absoluta URI:n eller **nullptr** om den relativa URI:n inte kan lösas.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
