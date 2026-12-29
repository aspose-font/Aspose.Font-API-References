---
title: "System::Diagnostics::TraceListenerCollection Klasse"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font für C++"
description: "System::Diagnostics::TraceListenerCollection Klasse. Stellt eine Liste von TraceListener-Objekten bereit. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 900
url: /de/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Stellt eine Liste von [TraceListener](../tracelistener/) Objekten bereit. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Fügt einen Listener am Ende der Liste hinzu. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Fügt ein Array von Listenern am Ende der Liste hinzu. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Fügt den Inhalt einer anderen Listener-Sammlung am Ende der Liste hinzu. |
| [AddRange](./addrange/)(IEnumerablePtr) | RTTI-Daten. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Setzt den Listener an der angegebenen Position. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Fügt Listener an der angegebenen Position ein. |
| [TraceListenerCollection](./tracelistenercollection/)() | Erstellt eine leere Sammlung. |
## Siehe auch

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
