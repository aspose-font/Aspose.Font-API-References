---
title: "System::Xml::Schema::XmlSchemaIdentityConstraint Klasse"
linktitle: "XmlSchemaIdentityConstraint"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaIdentityConstraint Klasse. Klasse für die Identitätsbeschränkungen: key, keyref und unique Elemente in C++."
type: docs
weight: 3400
url: /de/cpp/system.xml.schema/xmlschemaidentityconstraint/
---
## XmlSchemaIdentityConstraint class


Klasse für die Identitätsbeschränkungen: **key**, **keyref** und **unique** Elemente.

```cpp
class XmlSchemaIdentityConstraint : public System::Xml::Schema::XmlSchemaAnnotated
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Fields](./get_fields/)() | Gibt die Sammlung von Feldern zurück, die als Kinder für den Ausdrucksselektor der XML Path Language ([XPath](../../system.xml.xpath/)) gelten. |
| [get_Name](./get_name/)() | Gibt den Namen der Identitätsbeschränkung zurück. |
| [get_QualifiedName](./get_qualifiedname/)() | Gibt den qualifizierten Namen der Identitätsbeschränkung zurück, der die Nachkompilierungsinterpretation des Werts **QualifiedName** enthält. |
| [get_Selector](./get_selector/)() | Gibt das Element **selector** des Ausdrucks [XPath](../../system.xml.xpath/) zurück. |
| [set_Name](./set_name/)(const String\&) | Setzt den Namen der Identitätsbeschränkung. |
| [set_Selector](./set_selector/)(const SharedPtr\<XmlSchemaXPath\>\&) | Setzt das Element **selector** des Ausdrucks [XPath](../../system.xml.xpath/). |
| [XmlSchemaIdentityConstraint](./xmlschemaidentityconstraint/)() | Initialisiert eine neue Instanz der Klasse [XmlSchemaIdentityConstraint](./). |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [XmlSchemaAnnotated](../xmlschemaannotated/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
