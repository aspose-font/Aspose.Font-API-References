---
title: "System::Xml::XmlSecureResolver::GetEntity metod"
linktitle: "GetEntity"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlSecureResolver::GetEntity metod. Kartlägger en URI till ett objekt som innehåller den faktiska resursen i C++."
type: docs
weight: 200
url: /sv/cpp/system.xml/xmlsecureresolver/getentity/
---
## XmlSecureResolver::GetEntity method


Mappar en URI till ett objekt som innehåller den faktiska resursen.

```cpp
SharedPtr<Object> System::Xml::XmlSecureResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | URI:n som returneras från anropet [XmlSecureResolver::ResolveUri(SharedPtr<Uri>, String)](../resolveuri/). |
| roll | Sträng | För närvarande används den inte. |
| ofObjectToReturn | const TypeInfo\& | Typen av objekt att returnera. Den aktuella versionen returnerar endast Stream-objekt. |

### ReturnValue

Strömmen som returneras genom att anropa **GetEntity** på den underliggande [XmlResolver](../../xmlresolver/). Om en annan typ än Stream anges, returnerar metoden **nullptr**.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlSecureResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
