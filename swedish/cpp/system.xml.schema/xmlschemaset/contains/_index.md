---
title: "System::Xml::Schema::XmlSchemaSet::Contains‑metoden"
linktitle: "Contains"
second_title: "Aspose.Font för C++"
description: "System::Xml::Schema::XmlSchemaSet::Contains‑metoden. Anger om det angivna XML Schema‑definitionsspråket (XSD) XmlSchema‑objektet finns i XmlSchemaSet i C++."
type: docs
weight: 400
url: /sv/cpp/system.xml.schema/xmlschemaset/contains/
---
## XmlSchemaSet::Contains(const SharedPtr\<XmlSchema\>\&) method


Anger om det angivna XML [Schema](../../) definitionsspråket (XSD) [XmlSchema](../../xmlschema/)‑objektet finns i [XmlSchemaSet](../).

```cpp
bool System::Xml::Schema::XmlSchemaSet::Contains(const SharedPtr<XmlSchema> &schema)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| schema | const SharedPtr\<XmlSchema\>\& | [XmlSchema](../../xmlschema/) objektet. |

### ReturnValue

**true** if the [XmlSchema](../../xmlschema/) object is in the [XmlSchemaSet](../); otherwise, **false**.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaSet::Contains(String) method


Indikerar om ett XML [Schema](../../) definitionsspråk (XSD) schema med den specificerade mål‑namnutrymmet‑URI:n finns i [XmlSchemaSet](../).

```cpp
bool System::Xml::Schema::XmlSchemaSet::Contains(String targetNamespace)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| targetNamespace | Sträng | Schemat **targetNamespace**‑egenskapen. |

### ReturnValue

**true** if a schema with the specified target namespace URI is in the [XmlSchemaSet](../); otherwise, **false**.

## Se även

* Class [String](../../../system/string/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
