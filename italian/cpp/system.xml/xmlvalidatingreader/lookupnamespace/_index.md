---
title: "System::Xml::XmlValidatingReader::LookupNamespace method"
linktitle: "LookupNamespace"
second_title: "Aspose.Font per C++"
description: "System::Xml::XmlValidatingReader::LookupNamespace method. Risolve un prefisso di spazio dei nomi nell'ambito dell'elemento corrente in C++."
type: docs
weight: 3400
url: /it/cpp/system.xml/xmlvalidatingreader/lookupnamespace/
---
## XmlValidatingReader::LookupNamespace method


Risolvi un prefisso di spazio dei nomi nell'ambito dell'elemento corrente.

```cpp
String System::Xml::XmlValidatingReader::LookupNamespace(const String &prefix) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| prefisso | const String\\& | Il prefisso il cui Uniform Resource Identifier (URI) dello spazio dei nomi si desidera risolvere. Per corrispondere allo spazio dei nomi predefinito, passare una stringa vuota. |

### ReturnValue

L'URI del namespace a cui il prefisso è mappato o **nullptr** se non viene trovato alcun prefisso corrispondente.

## Vedi anche

* Class [String](../../../system/string/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
