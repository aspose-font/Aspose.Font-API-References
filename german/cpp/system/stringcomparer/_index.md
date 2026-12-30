---
title: "System::StringComparer‑Klasse"
linktitle: "StringComparer"
second_title: "Aspose.Font für C++"
description: "System::StringComparer‑Klasse. Vergleicht Zeichenketten mithilfe verschiedener Vergleichsmodi. Objekte dieser Klasse dürfen nur über die Funktion System::MakeObject() erstellt werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 6800
url: /de/cpp/system/stringcomparer/
---
## StringComparer class


Vergleicht Zeichenketten mithilfe verschiedener Vergleichsmodi. Objekte dieser Klasse dürfen nur über die Funktion [System::MakeObject()](../makeobject/) erstellt werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../smartptr/)-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben.

```cpp
class StringComparer : public virtual System::Object,
                       public System::Collections::Generic::IComparer<String>,
                       public System::Collections::Generic::IEqualityComparer<String>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Compare](./compare/)(args_type, args_type) const override | Vergleicht zwei Zeichenketten anhand der aktuellen Einstellungen. |
| static [Create](./create/)(const System::SharedPtr\<System::Globalization::CultureInfo\>\&, bool) | Erstellt einen kulturspezifischen Vergleichsoperator. |
| [Equals](./equals/)(String, String) const override | Prüft, ob zwei Zeichenketten anhand der aktuellen Einstellungen gleich sind. |
| static [get_CurrentCulture](./get_currentculture/)() | Singleton des Vergleichsoperators für die aktuelle Kultur. |
| static [get_CurrentCultureIgnoreCase](./get_currentcultureignorecase/)() | Singleton des aktuellen Kultur‑case‑ignorierenden Vergleichers. |
| static [get_InvariantCulture](./get_invariantculture/)() | Singleton des invariant‑Kultur‑Vergleichers. |
| static [get_InvariantCultureIgnoreCase](./get_invariantcultureignorecase/)() | Singleton des invariant‑Kultur‑case‑ignorierenden Vergleichers. |
| static [get_Ordinal](./get_ordinal/)() | Singleton des ordinalen Vergleichers. |
| static [get_OrdinalIgnoreCase](./get_ordinalignorecase/)() | Singleton des ordinalen case‑ignorierenden Vergleichers. |
| [GetHashCode](./gethashcode/)(String) const override | Ermittelt den Hashcode des Strings. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [args_type](./args_type/) | RTTI-Informationen. |
## Siehe auch

* Class [Object](../object/)
* Class [IComparer](../../system.collections.generic/icomparer/)
* Class [IEqualityComparer](../../system.collections.generic/iequalitycomparer/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
