---
title: "System::Xml::XmlUrlResolver::ResolveUri Methode"
linktitle: "ResolveUri"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlUrlResolver::ResolveUri Methode. Ermittelt die absolute URI aus der Basis- und der relativen URI in C++."
type: docs
weight: 300
url: /de/cpp/system.xml/xmlurlresolver/resolveuri/
---
## XmlUrlResolver::ResolveUri method


Löst den absoluten URI aus dem Basis-URI und relativen URIs auf.

```cpp
SharedPtr<Uri> System::Xml::XmlUrlResolver::ResolveUri(SharedPtr<Uri> baseUri, String relativeUri) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| baseUri | SharedPtr\<Uri\> | Die Basis-URI, die zum Auflösen der relativen URI verwendet wird. |
| relativeUri | String | Der URI zum Auflösen. Der URI kann absolut oder relativ sein. Wenn er absolut ist, ersetzt dieser Wert effektiv den **baseUri**-Wert. Wenn er relativ ist, wird er mit dem **baseUri** kombiniert, um einen absoluten URI zu erzeugen. |

### ReturnValue

Der absolute URI oder **nullptr**, falls der relative URI nicht aufgelöst werden kann.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [XmlUrlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
