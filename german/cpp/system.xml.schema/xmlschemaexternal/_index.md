---
title: "System::Xml::Schema::XmlSchemaExternal Klasse"
linktitle: "XmlSchemaExternal"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaExternal Klasse. Stellt Informationen über das eingeschlossene Schema in C++ bereit."
type: docs
weight: 2800
url: /de/cpp/system.xml.schema/xmlschemaexternal/
---
## XmlSchemaExternal class


Bietet Informationen über das enthaltene Schema.

```cpp
class XmlSchemaExternal : public System::Xml::Schema::XmlSchemaObject
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Id](./get_id/)() | Gibt die String-ID zurück. |
| [get_Schema](./get_schema/)() | Gibt das [XmlSchema](../xmlschema/) für das referenzierte Schema zurück. |
| [get_SchemaLocation](./get_schemalocation/)() | Gibt den Uniform Resource Identifier (URI)-Ort für das Schema zurück, der dem Schema‑Prozessor mitteilt, wo das Schema physisch gespeichert ist. |
| [get_UnhandledAttributes](./get_unhandledattributes/)() | Gibt die qualifizierten Attribute zurück, die nicht zum Ziel‑Namensraum des Schemas gehören. |
| [set_Id](./set_id/)(const String\&) | Setzt die String-ID. |
| [set_Schema](./set_schema/)(const SharedPtr\<XmlSchema\>\&) | Setzt das [XmlSchema](../xmlschema/) für das referenzierte Schema. |
| [set_SchemaLocation](./set_schemalocation/)(const String\&) | Setzt den Uniform Resource Identifier (URI)-Ort für das Schema, der dem Schema‑Prozessor mitteilt, wo das Schema physisch gespeichert ist. |
| [set_UnhandledAttributes](./set_unhandledattributes/)(const ArrayPtr\<SharedPtr\<XmlAttribute\>\>\&) | Setzt die qualifizierten Attribute, die nicht zum Ziel‑Namensraum des Schemas gehören. |
| [XmlSchemaExternal](./xmlschemaexternal/)() | Initialisiert eine neue Instanz der Klasse [XmlSchemaExternal](./). |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [XmlSchemaObject](../xmlschemaobject/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
