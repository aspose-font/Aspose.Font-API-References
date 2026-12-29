---
title: "System::Xml::Schema::XmlSchemaSet::Reprocess‑metoden"
linktitle: "Bearbeta om"
second_title: "Aspose.Font för C++"
description: "System::Xml::Schema::XmlSchemaSet::Reprocess‑metoden. Bearbetar om ett XML Schema‑definitionsspråket (XSD) schema som redan finns i XmlSchemaSet i C++."
type: docs
weight: 1500
url: /sv/cpp/system.xml.schema/xmlschemaset/reprocess/
---
## XmlSchemaSet::Reprocess method


Bearbetar om ett XML [Schema](../../) definitionsspråket (XSD) schema som redan finns i [XmlSchemaSet](../).

```cpp
SharedPtr<XmlSchema> System::Xml::Schema::XmlSchemaSet::Reprocess(SharedPtr<XmlSchema> schema)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| schema | SharedPtr\<XmlSchema\> | Schemat att bearbeta om. |

### ReturnValue

Ett [XmlSchema](../../xmlschema/)‑objekt om schemat är ett giltigt schema. Om schemat inte är giltigt och en [ValidationEventHandler](../../validationeventhandler/) har angetts, returneras **nullptr** och den lämpliga valideringshändelsen utlöses. Annars kastas ett [XmlSchemaException](../../xmlschemaexception/).

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
