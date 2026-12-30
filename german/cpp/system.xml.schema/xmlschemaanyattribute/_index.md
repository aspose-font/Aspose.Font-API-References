---
title: "System::Xml::Schema::XmlSchemaAnyAttribute class"
linktitle: "XmlSchemaAnyAttribute"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaAnyAttribute Klasse. Stellt das anyAttribute-Element des World Wide Web Consortium (W3C) in C++ dar."
type: docs
weight: 900
url: /de/cpp/system.xml.schema/xmlschemaanyattribute/
---
## XmlSchemaAnyAttribute class


Stellt das **anyAttribute**-Element des World Wide [Web](../../system.web/) Consortium (W3C) dar.

```cpp
class XmlSchemaAnyAttribute : public System::Xml::Schema::XmlSchemaAnnotated
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Namespace](./get_namespace/)() | Gibt die Namespaces zurück, die die verwendbaren Attribute enthalten. |
| [get_ProcessContents](./get_processcontents/)() | Gibt Informationen darüber zurück, wie eine Anwendung oder ein XML-Prozessor die Validierung von XML-Dokumenten für die durch das **anyAttribute**-Element angegebenen Attribute handhaben soll. |
| [set_Namespace](./set_namespace/)(const String\&) | Legt die Namespaces fest, die die verwendbaren Attribute enthalten. |
| [set_ProcessContents](./set_processcontents/)(XmlSchemaContentProcessing) | Legt Informationen fest, wie eine Anwendung oder ein XML-Prozessor die Validierung von XML-Dokumenten für die durch das **anyAttribute**-Element angegebenen Attribute handhaben soll. |
| [XmlSchemaAnyAttribute](./xmlschemaanyattribute/)() | Initialisiert eine neue Instanz der [XmlSchemaAnyAttribute](./) Klasse. |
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
