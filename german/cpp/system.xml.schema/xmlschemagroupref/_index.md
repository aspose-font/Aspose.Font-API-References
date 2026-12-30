---
title: "System::Xml::Schema::XmlSchemaGroupRef Klasse"
linktitle: "XmlSchemaGroupRef"
second_title: "Aspose.Font für C++"
description: "System::Xml::Schema::XmlSchemaGroupRef Klasse. Stellt das **group**‑Element mit dem **ref**‑Attribut aus dem XML‑Schema dar, wie vom World Wide Web Consortium (W3C) festgelegt. Diese Klasse wird innerhalb komplexer Typen verwendet, die auf eine Gruppe verweisen, die auf Schema‑Ebene definiert ist, in C++."
type: docs
weight: 3300
url: /de/cpp/system.xml.schema/xmlschemagroupref/
---
## XmlSchemaGroupRef class


Stellt das **group**‑Element mit dem **ref**‑Attribut aus dem XML [Schema](../) dar, wie vom World Wide [Web](../../system.web/) Consortium (W3C) festgelegt. Diese Klasse wird innerhalb komplexer Typen verwendet, die auf ein **group** verweisen, das auf **schema**‑Ebene definiert ist.

```cpp
class XmlSchemaGroupRef : public System::Xml::Schema::XmlSchemaParticle
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Particle](./get_particle/)() | Gibt eine der Klassen [XmlSchemaChoice](../xmlschemachoice/), [XmlSchemaAll](../xmlschemaall/) oder [XmlSchemaSequence](../xmlschemasequence/) zurück, die die nach der Kompilierung interpretierte **Particle**‑Wert enthält. |
| [get_RefName](./get_refname/)() | Gibt den Namen einer in diesem Schema definierten Gruppe zurück (oder eines anderen Schemas, das durch den angegebenen Namespace angegeben ist). |
| [set_RefName](./set_refname/)(const SharedPtr\<XmlQualifiedName\>\&) | Setzt den Namen einer in diesem Schema definierten Gruppe (oder eines anderen Schemas, das durch den angegebenen Namespace angegeben ist). |
| [XmlSchemaGroupRef](./xmlschemagroupref/)() | Initialisiert eine neue Instanz der Klasse [XmlSchemaGroupRef](./). |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [XmlSchemaParticle](../xmlschemaparticle/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
