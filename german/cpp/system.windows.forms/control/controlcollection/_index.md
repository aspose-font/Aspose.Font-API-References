---
title: "System::Windows::Forms::Control::ControlCollection Klasse. Sammlung von Steuerelementen. Nicht in C++ implementiert."
linktitle: "Sammlung von Steuerelementen. Nicht implementiert."
second_title: "Aspose.Font für C++"
description: "Fügt ein Steuerelement in die Sammlung ein."
type: docs
weight: 200
url: /de/cpp/system.windows.forms/control/controlcollection/
---
## ControlCollection class


Fügt mehrere Steuerelemente in die Sammlung ein.

```cpp
class ControlCollection : public System::Collections::Generic::IList<System::SharedPtr<Control>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const System::SharedPtr\<Control\>\&) override | Löscht alle Steuerelemente aus der Sammlung. |
| virtual [AddRange](./addrange/)(System::ArrayPtr\<System::SharedPtr\<Control\>\>) | Prüft, ob ein bestimmtes Steuerelement in der Sammlung vorhanden ist. |
| [Clear](./clear/)() override | Prüft, ob ein Steuerelement mit einem bestimmten Namen in der Sammlung vorhanden ist. |
| [Contains](./contains/)(const System::SharedPtr\<Control\>\&) const override | Kopiert den Inhalt der Sammlung in vorhandene Array-Elemente. |
| virtual [ContainsKey](./containskey/)(System::String) const | Sucht das benannte Steuerelement in der Sammlung. Optional werden die Sammlungen enthaltener Steuerelemente rekursiv geprüft. |
| [ControlCollection](./controlcollection/)(const System::SharedPtr\<Control\>\&) | Konstruktor. |
| [CopyTo](./copyto/)(System::ArrayPtr\<System::SharedPtr\<Control\>\>, int) override | Ermittelt die Anzahl der Steuerelemente in der Sammlung. |
| [Find](./find/)(const System::String\&, bool) const | Ermittelt das Eigentümer-Steuerelement der Sammlung. |
| [get_Count](./get_count/)() const override | Sucht ein bestimmtes Steuerelement. |
| [get_Owner](./get_owner/)() const | Zugriff per Index. |
| [GetChildIndex](./getchildindex/)(const System::SharedPtr\<Control\>\&) const | Zugriff per Name. |
| virtual [GetChildIndex](./getchildindex/)(const System::SharedPtr\<Control\>\&, bool) const | Zugriff per Name. |
| [GetEnumerator](./getenumerator/)() override | Ruft den Enumerator ab, um durch die Sammlung zu iterieren. |
| [idx_get](./idx_get/)(int) const override | Zugriff nach Index. |
| virtual [idx_get](./idx_get/)(System::String) const | Zugriff nach Name. |
| [idx_set](./idx_set/)(int, System::SharedPtr\<Control\>) override | Zugriff nach Index. |
| virtual [idx_set](./idx_set/)(System::String, System::SharedPtr\<Control\>) | Zugriff nach Name. |
| [IndexOf](./indexof/)(const System::SharedPtr\<Control\>\&) const override | Sucht nach einem Steuerelement in der Sammlung. |
| virtual [IndexOfKey](./indexofkey/)(System::String) const | Sucht nach einem benannten Steuerelement in der Sammlung. |
| [Insert](./insert/)(int, const System::SharedPtr\<Control\>\&) override | Fügt das Steuerelement in die Sammlung ein. |
| [Remove](./remove/)(const System::SharedPtr\<Control\>\&) override | Entfernt das Steuerelement aus der Sammlung. |
| [RemoveAt](./removeat/)(int) override | Entfernt das Steuerelement aus der Sammlung. |
| virtual [RemoveByKey](./removebykey/)(System::String) | Entfernt das Steuerelement aus der Sammlung. |
| virtual [SetChildIndex](./setchildindex/)(const System::SharedPtr\<Control\>\&, int) | Verschiebt das Steuerelement an eine neue Position. |
## Siehe auch

* Class [IList](../../../system.collections.generic/ilist/)
* Class [Control](../)
* Namespace [System::Windows::Forms](../../)
* Library [Aspose.Font for C++](../../../)
