---
title: "System::Collections::Generic::BaseSet Klasse"
linktitle: "BaseSet"
second_title: "Aspose.Font für C++"
description: "Wie man die Klasse System::Collections::Generic::BaseSet in C++ verwendet."
type: docs
weight: 800
url: /de/cpp/system.collections.generic/baseset/
---
## BaseSet class




```cpp
template<typename T,typename SET_T>class BaseSet : public virtual System::Object,
                                                   public System::Collections::Generic::ICollection<T>,
                                                   public System::Collections::Generic::IReadOnlyCollection<T>
```

## Nested classes

* Class [Enumerator](./enumerator/)
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [_add_range](./_add_range/)(std::initializer_list\<T\>) | C++‑spezifisch. |
| [Add](./add/)(const T\&) override | Fügt ein Element zum Set hinzu. |
| [begin](./begin/)() const | Gibt einen Iterator auf das erste Element der const‑qualifizierten Sammlung zurück. |
| [cbegin](./cbegin/)() const | Gibt einen Iterator auf das erste const‑qualifizierte Element der Sammlung zurück. |
| [cend](./cend/)() const | Gibt einen Iterator für ein nicht existierendes const‑qualifiziertes Element hinter dem Ende der Sammlung zurück. |
| [Clear](./clear/)() override | Löscht alle Elemente im Set. |
| [Contains](./contains/)(const T\&) const override | Prüft, ob ein Element im Set vorhanden ist. |
| [CopyTo](./copyto/)(ArrayPtr\<T\>, int) override | Kopiert Hash-Inhalte in vorhandene Array-Elemente. |
| [data](./data/)() | Zugriff auf die zugrunde liegende Datenstruktur. |
| [data](./data/)() const | Zugriff auf die zugrunde liegende Datenstruktur. |
| [end](./end/)() const | Gibt einen Iterator für ein nicht vorhandenes Element hinter dem Ende der const‑qualifizierten Sammlung zurück. |
| [get_Count](./get_count/)() const override | Ermittelt die Anzahl der Elemente im Set. |
| [GetEnumerator](./getenumerator/)() override | Erstellt Aufzählung. |
| [Remove](./remove/)(const T\&) override | Entfernt ein Element aus dem Set. |
| [TryAdd](./tryadd/)(const T\&) | Fügt ein Element zum Set hinzu. |
| [UnionWith](./unionwith/)(const SharedPtr\<IEnumerable\<T\>\>\&) |  |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Gibt die Implementierung des begin const-Iterators für den aktuellen Container zurück. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Gibt die Implementierung des begin-Iterators für den aktuellen Container zurück. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Gibt die Implementierung des end const-Iterators für den aktuellen Container zurück. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Gibt die Implementierung des end-Iterators für den aktuellen Container zurück. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [BaseType](./basetype/) | Implementiertes Interface. |
| [const_iterator](./const_iterator/) | Konstanter Iterator-Typ. |
| [IEnumerablePtr](./ienumerableptr/) | Zeiger auf die Enumerable‑Schnittstelle. |
| [IEnumeratorPtr](./ienumeratorptr/) | [Enumerator](./enumerator/) Zeiger. |
| [iterator](./iterator/) | Iterator-Typ. |
| [set_t](./set_t/) | Zugrundeliegender Datentyp. |
| [ThisPtr](./thisptr/) | Zeigertyp. |
| [ThisType](./thistype/) | Selbsttyp. |
| [ValueType](./valuetype/) | Werttyp. |
## Siehe auch

* Class [Object](../../system/object/)
* Class [ICollection](../icollection/)
* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
