---
title: "System::Xml::Schema::XmlSchemaRedefine Klasse"
linktitle: "XmlSchemaRedefine"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaRedefine Klasse. Stellt das redefine‑Element aus XML Schema dar, wie vom World Wide Web Consortium (W3C) spezifiziert. Diese Klasse kann verwendet werden, um einfache und komplexe Typen, Gruppen und Attributgruppen aus externen Schemadateien im aktuellen Schema neu zu definieren. Sie kann außerdem zur Versionsverwaltung der Schema‑Elemente in C++ eingesetzt werden."
type: docs
weight: 5600
url: /de/cpp/system.xml.schema/xmlschemaredefine/
---
## XmlSchemaRedefine class


Stellt das **redefine**‑Element aus XML [Schema](../) dar, wie vom World Wide [Web](../../system.web/) Consortium (W3C) spezifiziert. Diese Klasse kann verwendet werden, um einfache und komplexe Typen, Gruppen und Attributgruppen aus externen Schemadateien im aktuellen Schema neu zu definieren. Sie kann außerdem zur Versionsverwaltung der Schema‑Elemente eingesetzt werden.

```cpp
class XmlSchemaRedefine : public System::Xml::Schema::XmlSchemaExternal
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_AttributeGroups](./get_attributegroups/)() | Gibt die [XmlSchemaObjectTable](../xmlschemaobjecttable/) zurück, für alle Attribute im Schema, die den nach der Kompilierung interpretierten **AttributeGroups**‑Wert enthalten. |
| [get_Groups](./get_groups/)() | Gibt die [XmlSchemaObjectTable](../xmlschemaobjecttable/) zurück, für alle Gruppen im Schema, die den nach der Kompilierung interpretierten **Groups**‑Wert enthalten. |
| [get_Items](./get_items/)() | Gibt die Sammlung der folgenden Klassen zurück: [XmlSchemaAnnotation](../xmlschemaannotation/), [XmlSchemaAttributeGroup](../xmlschemaattributegroup/), [XmlSchemaComplexType](../xmlschemacomplextype/), [XmlSchemaSimpleType](../xmlschemasimpletype/), und [XmlSchemaGroup](../xmlschemagroup/). |
| [get_SchemaTypes](./get_schematypes/)() | Gibt die [XmlSchemaObjectTable](../xmlschemaobjecttable/) zurück, für alle einfachen und komplexen Typen im Schema, die den nach der Kompilierung interpretierten **SchemaTypes**‑Wert enthalten. |
| [XmlSchemaRedefine](./xmlschemaredefine/)() | Initialisiert eine neue Instanz der Klasse [XmlSchemaRedefine](./). |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [XmlSchemaExternal](../xmlschemaexternal/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
