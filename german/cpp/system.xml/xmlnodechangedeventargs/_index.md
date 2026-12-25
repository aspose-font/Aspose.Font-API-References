---
title: "System::Xml::XmlNodeChangedEventArgs‑Klasse"
linktitle: "XmlNodeChangedEventArgs"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlNodeChangedEventArgs‑Klasse. Stellt Daten für die Ereignisse XmlDocument::NodeChanged, XmlDocument::NodeChanging, XmlDocument::NodeInserted, XmlDocument::NodeInserting, XmlDocument::NodeRemoved und XmlDocument::NodeRemoving in C++ bereit."
type: docs
weight: 2600
url: /de/cpp/system.xml/xmlnodechangedeventargs/
---
## XmlNodeChangedEventArgs class


Stellt Daten für die Ereignisse [XmlDocument::NodeChanged](../xmldocument/nodechanged/), [XmlDocument::NodeChanging](../xmldocument/nodechanging/), [XmlDocument::NodeInserted](../xmldocument/nodeinserted/), [XmlDocument::NodeInserting](../xmldocument/nodeinserting/), [XmlDocument::NodeRemoved](../xmldocument/noderemoved/) und [XmlDocument::NodeRemoving](../xmldocument/nodemoving/) bereit.

```cpp
class XmlNodeChangedEventArgs : public System::EventArgs
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Action](./get_action/)() | Gibt einen Wert zurück, der angibt, welcher Typ von Knotenänderungsereignis auftritt. |
| [get_NewParent](./get_newparent/)() | Gibt den Wert von [XmlNode::get_ParentNode](../xmlnode/get_parentnode/) zurück, nachdem die Operation abgeschlossen ist. |
| [get_NewValue](./get_newvalue/)() | Gibt den neuen Wert des Knotens zurück. |
| [get_Node](./get_node/)() | Gibt den [XmlNode](../xmlnode/) zurück, der hinzugefügt, entfernt oder geändert wird. |
| [get_OldParent](./get_oldparent/)() | Gibt den Wert von [XmlNode::get_ParentNode](../xmlnode/get_parentnode/) zurück, bevor die Operation begann. |
| [get_OldValue](./get_oldvalue/)() | Gibt den ursprünglichen Wert des Knotens zurück. |
| [XmlNodeChangedEventArgs](./xmlnodechangedeventargs/)(const SharedPtr\<XmlNode\>\&, const SharedPtr\<XmlNode\>\&, const SharedPtr\<XmlNode\>\&, const String\&, const String\&, XmlNodeChangedAction) | Initialisiert eine neue Instanz der [XmlNodeChangedEventArgs](./)‑Klasse. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | Ein statisches Mitglied, das einen "leeren" [EventArgs](../../system/eventargs/) Shared-Pointer (Null-Pointer) darstellt. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [EventArgs](../../system/eventargs/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
