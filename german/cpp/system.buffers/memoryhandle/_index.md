---
title: "System::Buffers::MemoryHandle class"
linktitle: "MemoryHandle"
second_title: "Aspose.Font für C++"
description: "System::Buffers::MemoryHandle-Klasse. Stellt einen Handle zu einem Speicherblock in C++ dar."
type: docs
weight: 500
url: /de/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Stellt einen Handle zu einem Speicherblock dar.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Gibt Ressourcen frei, die vom Speicher-Handle gehalten werden. |
| [get_Pointer](./get_pointer/)() const | Ermittelt den rohen Speicherzeiger, der mit diesem Handle verknüpft ist. |
| [MemoryHandle](./memoryhandle/)(void *) | Initialisiert eine neue Instanz des Typs [MemoryHandle](./). |
## Hinweise


Dieser Werttyp umschließt einen rohen Speicherzeiger und bietet eine entkoppelbare Handle-Abstraktion. Er wird verwendet, um den Besitz eines Speicherbereichs in bufferbezogenen APIs darzustellen. Die eigentliche Speicherverwaltung (Allokation und Deallokation) wird von diesem Typ nicht durchgeführt. Alle Objekte sind in C++ unbeweglich, daher hält er einfach einen Zeiger auf den Speicherblock.
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
