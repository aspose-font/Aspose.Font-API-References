---
title: "System::Xml::XmlUrlResolver::GetEntity metod"
linktitle: "GetEntity"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlUrlResolver::GetEntity metod. Kartlägger en URI till ett objekt som innehåller den faktiska resursen i C++."
type: docs
weight: 200
url: /sv/cpp/system.xml/xmlurlresolver/getentity/
---
## XmlUrlResolver::GetEntity method


Mappar en URI till ett objekt som innehåller den faktiska resursen.

```cpp
SharedPtr<Object> System::Xml::XmlUrlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | URI:n som returneras från anropet [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../../xmlresolver/resolveuri/). |
| roll | Sträng | För närvarande används den inte. |
| ofObjectToReturn | const TypeInfo\& | Typen av objekt som ska returneras. Den aktuella implementeringen returnerar endast Stream-objekt. |

### ReturnValue

Ett stream-objekt eller **nullptr** om en annan typ än stream anges.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlUrlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
