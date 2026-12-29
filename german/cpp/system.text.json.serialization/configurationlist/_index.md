---
title: "System::Text::Json::Serialization::ConfigurationList Klasse"
linktitle: "ConfigurationList"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::ConfigurationList Klasse in C++ verwendet."
type: docs
weight: 100
url: /de/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Gibt einen Iterator zurück, der auf das erste Element (falls vorhanden) der Sammlung zeigt. |
| [begin](./begin/)() const | Gibt einen Iterator zurück, der auf das erste Element (falls vorhanden) der const-qualifizierten Instanz der Sammlung zeigt. |
| [cbegin](./cbegin/)() const | Gibt einen Iterator zurück, der auf das erste const-qualifizierte Element (falls vorhanden) der Sammlung zeigt. |
| [cend](./cend/)() const | Erhält einen Iterator, der direkt nach dem letzten const‑qualifizierten Element (falls vorhanden) der Sammlung zeigt. |
| [Clear](./clear/)() override | Löscht alle Elemente aus der Sammlung. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Erhält einen Iterator, der direkt nach dem letzten Element (falls vorhanden) der Sammlung zeigt. |
| [end](./end/)() const | Erhält einen Iterator, der direkt nach dem letzten Element (falls vorhanden) der const‑qualifizierten Instanz der Sammlung zeigt. |
| [get_Count](./get_count/)() const override | Liefert die Anzahl der Elemente in der Sammlung. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Überprüft, ob die Sammlung schreibgeschützt ist. |
| [GetEnumerator](./getenumerator/)() override | Ruft den Enumerator ab. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Ermittelt den Index des ersten Auftretens des Elements im Container. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Erhält einen Iterator, der auf das erste Element (falls vorhanden) der const‑qualifizierten Instanz der Sammlung zeigt. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Gibt einen Iterator zurück, der auf das erste Element (falls vorhanden) der Sammlung zeigt. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Erhält einen Iterator, der direkt nach dem letzten Element (falls vorhanden) der const‑qualifizierten Instanz der Sammlung zeigt. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Erhält einen Iterator, der direkt nach dem letzten Element (falls vorhanden) der Sammlung zeigt. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [const_iterator](./const_iterator/) | Konstanter Iterator-Typ. |
| [iterator](./iterator/) | Iterator-Typ. |
| [iterator_holder_type](./iterator_holder_type/) | Ein Sammlungstyp, dessen Iterator‑Typen als Iterator‑Typen in der aktuellen Sammlung verwendet werden. |
| [virtualized_iterator](./virtualized_iterator/) | Virtualisierter Typ. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Virtualisierter Elementtyp. |
## Siehe auch

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
