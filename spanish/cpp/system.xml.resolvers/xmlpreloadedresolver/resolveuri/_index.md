---
title: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri método"
linktitle: "ResolveUri"
second_title: "Aspose.Font para C++"
description: "System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri método. Resuelve la URI absoluta a partir de las URIs base y relativa en C++."
type: docs
weight: 600
url: /es/cpp/system.xml.resolvers/xmlpreloadedresolver/resolveuri/
---
## XmlPreloadedResolver::ResolveUri method


Resuelve el URI absoluto a partir de los URIs base y relativos.

```cpp
SharedPtr<Uri> System::Xml::Resolvers::XmlPreloadedResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | El URI base usado para resolver el URI relativo. |
| relativeUri | Cadena | El URI a resolver. El URI puede ser absoluto o relativo. Si es absoluto, este valor reemplaza efectivamente el valor de **baseUri**. Si es relativo, se combina con el **baseUri** para crear un URI absoluto. |

### ReturnValue

El [Uri](../../../system/uri/) que representa la URI absoluta o **nullptr** si la URI relativa no puede resolverse.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlPreloadedResolver](../)
* Namespace [System::Xml::Resolvers](../../)
* Library [Aspose.Font for C++](../../../)
