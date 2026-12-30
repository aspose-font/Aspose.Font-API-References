---
title: "System::Buffers::MemoryHandle-klass"
linktitle: "MemoryHandle"
second_title: "Aspose.Font för C++"
description: "System::Buffers::MemoryHandle-klass. Representerar en hanterare för ett minnesblock i C++."
type: docs
weight: 500
url: /sv/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Representerar ett handtag till ett minnesblock.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Frigör resurser som hålls av minneshanteraren. |
| [get_Pointer](./get_pointer/)() const | Hämtar den råa minnespekaren som är associerad med denna hanterare. |
| [MemoryHandle](./memoryhandle/)(void *) | Initierar en ny instans av typen [MemoryHandle](./). |
## Anmärkningar


Denna värdetyp omsluter en rå minnespekare och tillhandahåller en avyttrbar handtagsabstraktion. Den används för att representera ägande av ett minnesområde i bufferrelaterade API:er. Faktisk minneshantering (allokering och deallokering) utförs inte av denna typ. Alla objekt är oflyttbara i C++, så den håller helt enkelt en pekare till minnesblocket.
## Se även

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
