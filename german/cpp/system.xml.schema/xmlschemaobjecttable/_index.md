---
title: "System::Xml::Schema::XmlSchemaObjectTable class"
linktitle: "XmlSchemaObjectTable"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaObjectTable class. Stellt die Sammlungen für enthaltene Elemente in der XmlSchema‑Klasse bereit (z. B. Attribute, AttributeGroups, Elemente usw.) in C++."
type: docs
weight: 5300
url: /de/cpp/system.xml.schema/xmlschemaobjecttable/
---
## XmlSchemaObjectTable class


Stellt die Sammlungen für enthaltene Elemente in der [XmlSchema](../xmlschema/)-Klasse bereit (z. B. Attribute, AttributeGroups, Elemente usw.).

```cpp
class XmlSchemaObjectTable : public System::Collections::Generic::IEnumerable<System::Collections::Generic::KeyValuePair<SharedPtr<System::Xml::XmlQualifiedName>, SharedPtr<System::Xml::Schema::XmlSchemaObject>>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Contains](./contains/)(const SharedPtr\<XmlQualifiedName\>\&) | Bestimmt, ob der angegebene qualifizierte Name in der Sammlung existiert. |
| [get_Count](./get_count/)() | Gibt die Anzahl der im [XmlSchemaObjectTable](./) enthaltenen Elemente zurück. |
| [get_Names](./get_names/)() | Gibt eine Sammlung aller benannten Elemente im [XmlSchemaObjectTable](./) zurück. |
| [get_Values](./get_values/)() | Gibt eine Sammlung aller Werte für alle Elemente im [XmlSchemaObjectTable](./) zurück. |
| [GetEnumerator](./getenumerator/)() override | Gibt einen Enumerator zurück, der das [XmlSchemaObjectTable](./) durchlaufen kann. |
| [idx_get](./idx_get/)(const SharedPtr\<XmlQualifiedName\>\&) | Gibt das im [XmlSchemaObjectTable](./) durch den qualifizierten Namen angegebene Element zurück. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
