---
title: "System::Xml::Schema::XmlSchemaValidationFlags enum"
linktitle: "XmlSchemaValidationFlags"
second_title: "Aspose.Font per C++"
description: "System::Xml::Schema::XmlSchemaValidationFlags enum. Specifica le opzioni di convalida dello schema utilizzate dalle classi XmlSchemaValidator e XmlReader in C++."
type: docs
weight: 7900
url: /it/cpp/system.xml.schema/xmlschemavalidationflags/
---
## XmlSchemaValidationFlags enum


Specifica le opzioni di convalida dello schema utilizzate dalle classi [XmlSchemaValidator](../xmlschemavalidator/) e [XmlReader](../../system.xml/xmlreader/).

```cpp
enum class XmlSchemaValidationFlags
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Nessuno | 0 | Non elaborare i vincoli di identità, gli schemi inline, i suggerimenti di posizione dello schema o segnalare avvisi di convalida dello schema. |
| ElaboraSchemaInline | 1 | Elabora gli schemi inline incontrati durante la convalida. |
| ElaboraPosizioneSchema | 2 | Elabora i suggerimenti di posizione dello schema (**xsi:schemaLocation**, **xsi:noNamespaceSchemaLocation**) incontrati durante la convalida. |
| SegnalaAvvisiConvalida | 4 | Segnala gli avvisi di convalida dello schema incontrati durante la convalida. |
| ElaboraVincoliIdentità | 8 | Elabora i vincoli di identità (**xs:ID**, **xs:IDREF**, **xs:key**, **xs:keyref**, **xs:unique**) incontrati durante la convalida. |
| ConsentiAttributiXml | 16 | Consenti gli attributi xml:* anche se non sono definiti nello schema. Gli attributi saranno convalidati in base al loro tipo di dato. |

## Vedi anche

* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
