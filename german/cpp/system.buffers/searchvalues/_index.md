---
title: "System::Buffers::SearchValues Klasse"
linktitle: "SearchValues"
second_title: "Aspose.Font für C++"
description: "System::Buffers::SearchValues Klasse. Stellt eine unveränderliche, schreibgeschützte Menge von Werten bereit, die für effizientes Suchen optimiert ist. Werte werden in einer Hash‑Menge gespeichert, sodass Contains() eine durchschnittliche O(1)-Suche in C++ durchführt."
type: docs
weight: 900
url: /de/cpp/system.buffers/searchvalues/
---
## SearchValues class


Stellt eine unveränderliche, schreibgeschützte Menge von Werten bereit, die für effizientes Suchen optimiert ist. Werte werden in einer Hash‑Menge gespeichert, sodass [Contains()](./contains/) eine durchschnittliche O(1)-Suche durchführt.

```cpp
template<typename T>class SearchValues : public System::Object
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der zu suchenden Werte. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Contains](./contains/)(T) const | Bestimmt, ob der angegebene Wert in der Menge enthalten ist. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Erstellt eine [SearchValues](./)-Instanz aus der angegebenen Menge von Werten. |
| [SearchValues](./searchvalues/)() | Konstruiert eine leere [SearchValues](./)-Instanz. |

## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
