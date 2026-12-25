---
title: "System::SmartPtrInfo Klasse"
linktitle: "SmartPtrInfo"
second_title: "Aspose.Font für C++"
description: "System::SmartPtrInfo Klasse. Dienstklasse zum Testen und Ändern des Inhalts von SmartPtr''s, ohne den endgültigen Typ zu kennen. Verwendet für Garbage Collection und die Erkennung von Schleifenreferenzen usw. Denken Sie an ''pointer to pointer''. Wir können den Basistyp von SmartPtr''s nicht verwenden, da er keinen hat; stattdessen benutzen wir diese ''info''‑Klasse in C++."
type: docs
weight: 6500
url: /de/cpp/system/smartptrinfo/
---
## SmartPtrInfo class


Dienstklasse zum Testen und Ändern des Inhalts von [SmartPtr](../smartptr/)'s, ohne den endgültigen Typ zu kennen. Verwendet für Garbage Collection und die Erkennung von Schleifenreferenzen usw. Denken Sie an 'pointer to pointer'. Wir können den Basistyp von [SmartPtr](../smartptr/)'s nicht verwenden, da er keinen hat; stattdessen benutzen wir diese 'info'-Klasse.

```cpp
class SmartPtrInfo
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getInternalPtr](./getinternalptr/)() const | Erhält das rohe Objekt, auf das der referenzierte Zeiger zeigt. |
| [getObject](./getobject/)() const | Erhält das Objekt, auf das der referenzierte Zeiger zeigt. |
| [getOwned](./getowned/)() const | Erhält den vom Objekt besessenen Zeiger. |
| [operator bool](./operatorbool/)() const | Prüft, ob das Info‑Objekt auf einen Nicht‑Null‑Zeiger zeigt. |
| [operator!](./operator!/)() const | Prüft, ob das Info‑Objekt nicht auf einen Nicht‑Null‑Zeiger zeigt. |
| [operator->](./operator-_/)() const | Ermöglicht das Aufrufen von Methoden des [Object](../object/), auf das der referenzierte Zeiger zeigt. |
| [operator<](./operator_/)(const SmartPtrInfo\&) const | Vergleicht (weniger‑als) die Werte von Zeigern, die von zwei Info‑Objekten referenziert werden. |
| [SmartPtrInfo](./smartptrinfo/)() | Erstellt ein leeres [SmartPtrInfo](./)-Objekt. |
| explicit [SmartPtrInfo](./smartptrinfo/)(const SmartPtr\<T\>\&) | Erstellt ein [SmartPtrInfo](./)-Objekt mit Informationen zu einem bestimmten Smart‑Pointer. |
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
