---
title: "System::Collections::ObjectModel::Collection class"
linktitle: "Sammlung"
second_title: "Aspose.Font für C++"
description: "System::Collections::ObjectModel::Collection-Klasse. Basistyp für generische Sammlungen. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 100
url: /de/cpp/system.collections.objectmodel/collection/
---
## Collection class


Basistyp für generische Sammlungen. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/)-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<class T>class Collection : public System::Collections::Generic::IList<T>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Elementtyp. |
## Nested classes

* Class [reverse_iterator_prototype](./reverse_iterator_prototype/)
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const T\&) override | Fügt dem Container einen Wert hinzu. |
| [Clear](./clear/)() override | Löscht alle Elemente. |
| [Collection](./collection/)() | Erstellt eine leere Sammlung. |
| [Collection](./collection/)(SharedPtr\<Generic::IList\<T\>\>) |  |
| [Contains](./contains/)(const T\&) const override | Prüft, ob das Element in der Sammlung vorhanden ist. |
| [CopyTo](./copyto/)(ArrayPtr\<T\>, int) override | Kopiert Sammlungs‑Elemente in vorhandene Array‑Elemente. |
| [crbegin](./crbegin/)() const | Ruft einen Reverse-Iterator zum letzten const-qualifizierten Element der Sammlung ab (erstes im Reverse). |
| [crend](./crend/)() const | Ruft einen Reverse-Iterator für ein nicht vorhandenes const-qualifiziertes Element vor dem Beginn der Sammlung ab. |
| [get_Count](./get_count/)() const override | Ermittelt die Anzahl der Elemente. |
| [get_Items](./get_items/)() | Interner Datenstruktur‑Zugriff. |
| [get_Items](./get_items/)() const | Interner Datenstruktur‑Zugriff. |
| [GetEnumerator](./getenumerator/)() override | Ruft den Enumerator ab, um durch die Sammlung zu iterieren. |
| [idx_get](./idx_get/)(int) const override | Ruft den Wert am angegebenen Index ab. |
| [idx_set](./idx_set/)(int, T) override | Setzt den Wert am angegebenen Index. |
| [IndexOf](./indexof/)(const T\&) const override | Sucht nach einem Element in der Sammlung. |
| [Insert](./insert/)(int, const T\&) override | Fügt das Element an der angegebenen Position ein. |
| [operator[]](./operator[]/)(int) | Ruft den Wert am angegebenen Index ab. |
| [operator[]](./operator[]/)(int) const | Ruft den Wert am angegebenen Index ab. |
| [rbegin](./rbegin/)() | Erhält einen Rückwärts-Iterator zum letzten Element der Sammlung (erstes im Rückwärtsmodus). |
| [rbegin](./rbegin/)() const | Erhält einen Rückwärts-Iterator zum letzten Element der const-qualifizierten Sammlung (erstes im Rückwärtsmodus). |
| [Remove](./remove/)(const T\&) override | Entfernt ein bestimmtes Element. |
| [RemoveAt](./removeat/)(int) override | Entfernt das Element an einer bestimmten Position. |
| [rend](./rend/)() | Erhält einen Rückwärts-Iterator für ein nicht vorhandenes Element vor dem Beginn der Sammlung. |
| [rend](./rend/)() const | Erhält einen Rückwärts-Iterator für ein nicht vorhandenes Element vor dem Beginn der const-qualifizierten Sammlung. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Macht gespeicherte Zeiger schwach (falls zutreffend). |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Gibt die Implementierung des begin const-Iterators für den aktuellen Container zurück. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Gibt die Implementierung des begin-Iterators für den aktuellen Container zurück. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Gibt die Implementierung des end const-Iterators für den aktuellen Container zurück. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Gibt die Implementierung des end-Iterators für den aktuellen Container zurück. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [const_reverse_iterator](./const_reverse_iterator/) |  |
| [reverse_iterator](./reverse_iterator/) |  |

## Siehe auch

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Collections::ObjectModel](../)
* Library [Aspose.Font for C++](../../)
