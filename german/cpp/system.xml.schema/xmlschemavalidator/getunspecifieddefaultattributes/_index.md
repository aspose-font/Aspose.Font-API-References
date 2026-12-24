---
title: "System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes Methode"
linktitle: "GetUnspecifiedDefaultAttributes"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes Methode. Validiert Identitätsbeschränkungen für die Standardattribute und füllt die angegebene List mit XmlSchemaAttribute-Objekten für alle Attribute mit Standardwerten, die zuvor nicht mit der XmlSchemaValidator::ValidateAttribute Methode im Elementkontext in C++ validiert wurden."
type: docs
weight: 900
url: /de/cpp/system.xml.schema/xmlschemavalidator/getunspecifieddefaultattributes/
---
## XmlSchemaValidator::GetUnspecifiedDefaultAttributes method


Validiert Identitätsbeschränkungen für die Standardattribute und füllt die angegebene Liste mit [XmlSchemaAttribute](../../xmlschemaattribute/) Objekten für alle Attribute mit Standardwerten, die nicht bereits mit der Methode [XmlSchemaValidator::ValidateAttribute](../validateattribute/) im Elementkontext validiert wurden.

```cpp
void System::Xml::Schema::XmlSchemaValidator::GetUnspecifiedDefaultAttributes(const SharedPtr<Collections::Generic::List<SharedPtr<Object>>> &defaultAttributes)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| defaultAttributes | const SharedPtr\<Collections::Generic::List\<SharedPtr\<Object\>\>\>\& | Eine Liste, die mit [XmlSchemaAttribute](../../xmlschemaattribute/) Objekten für alle Attribute, die während der Validierung im Elementkontext noch nicht aufgetreten sind, gefüllt wird. |

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [List](../../../system.collections.generic/list/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
