---
title: "System::Xml::Schema::XmlSeverityType enum"
linktitle: "XmlSeverityType"
second_title: "Aspose.Font för C++"
description: "System::Xml::Schema::XmlSeverityType enum. Representerar allvaret i valideringshändelsen i C++."
type: docs
weight: 8100
url: /sv/cpp/system.xml.schema/xmlseveritytype/
---
## XmlSeverityType enum


Representerar allvaret i valideringshändelsen.

```cpp
enum class XmlSeverityType
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Error | 0 | Anger att ett valideringsfel inträffade vid validering av instansdokumentet. Detta gäller dokumenttypdefinitioner (DTDs) och XML [Schema](../) definitionsspråk (XSD)-scheman. World Wide [Web](../../system.web/) Consortium (W3C)s giltighetskrav betraktas som fel. Om ingen valideringshändelsehanterare har skapats, kastas fel som ett undantag. |
| Warning | 1 | Anger att en valideringshändelse inträffade som inte är ett fel. En varning utfärdas vanligtvis när det saknas DTD eller XML [Schema](../) att validera ett specifikt element eller attribut mot. Till skillnad från fel kastar varningar inte ett undantag om det inte finns någon valideringshändelsehanterare. |

## Se även

* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
