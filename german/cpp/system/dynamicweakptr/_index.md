---
title: "Klasse System::DynamicWeakPtr"
linktitle: "DynamicWeakPtr"
second_title: "Aspose.Font für C++"
description: "Klasse System::DynamicWeakPtr. Smart‑Pointer‑Klasse, die die Zeigermodi der Template‑Argumente des gespeicherten Objekts verfolgt und nach jeder Zuweisung aktualisiert. Dieser Typ ist ein Zeiger zur Verwaltung der Löschung anderer Objekte. Er sollte auf dem Stack allokiert und in C++ an Funktionen entweder per Wert oder per const‑Referenz übergeben werden."
type: docs
weight: 2400
url: /de/cpp/system/dynamicweakptr/
---
## DynamicWeakPtr class


Smart‑Pointer‑Klasse, die die Zeigermodi von Template‑Argumenten des gespeicherten Objekts verfolgt und nach jeder Zuweisung aktualisiert. Dieser Typ ist ein Zeiger zur Verwaltung der Löschung anderer Objekte. Er sollte auf dem Stack alloziert und an Funktionen entweder per Wert oder per const‑Referenz übergeben werden.

```cpp
template<typename T,SmartPtrMode,unsigned int ...>class DynamicWeakPtr : public System::SmartPtr<T>
```


| Parameter | Beschreibung |
| --- | --- |
| Pointee | Typ. |
| trunkMode | Modus des Smart Pointers selbst, shared oder weak. |
| weakLeafs | Indizes der Template‑Argumente des gespeicherten Typs, die auf den Weak‑Pointer‑Modus gesetzt werden sollen. |
## Nested classes

* Class [Reference](./reference/)
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [DynamicWeakPtr](./dynamicweakptr/)(std::nullptr_t) | Erstellt einen null Smart Pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(Pointee_ *) | Erstellt einen Smart Pointer, der auf das gegebene Objekt zeigt. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr_\&) | Kopiert einen Smart Pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr\<Q\>\&) | Kopiert einen Smart Pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(const DynamicWeakPtr_\&) | Kopiert einen Smart Pointer. |
| [DynamicWeakPtr](./dynamicweakptr/)(SmartPtr_\&&) | Move‑konstruiert einen Smart Pointer. |
| [operator=](./operator=/)(SmartPtr_\&&) | Move‑zuweist einen Smart Pointer. |
| [operator=](./operator=/)(const SmartPtr_\&) | Kopiert zuweist einen Smart Pointer. |
| [operator=](./operator=/)(const SmartPtr\<Q\>\&) | Kopiert zuweist einen Smart Pointer. |
| [operator=](./operator=/)(typename SmartPtr_::Pointee_ *) | Weist Smart-Pointer zu. |
| [operator=](./operator=/)(std::nullptr_t) | Setzt Smart-Pointer auf null. |
| [operator==](./operator==/)(std::nullptr_t) const | Prüft, ob der Smart-Pointer null ist. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [DynamicWeakPtr_](./dynamicweakptr_/) | Selbsttyp-Alias. |
| [Pointee_](./pointee_/) | Pointee-Typ-Alias. |
| [SmartPtr_](./smartptr_/) | [SmartPtr](../smartptr/) Basisklassen-Alias. |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
