---
title: "System::ObjectExt::CoalesceAssign‑metod"
linktitle: "CoalesceAssign"
second_title: "Aspose.Font för C++"
description: "System::ObjectExt::CoalesceAssign‑metod. Implementation av ''??=''‑operatorns översättning i C++."
type: docs
weight: 600
url: /sv/cpp/system/objectext/coalesceassign/
---
## ObjectExt::CoalesceAssign method


Implementation av '??='-operatoröversättning.

```cpp
template<typename T0,typename T1> static T0 & System::ObjectExt::CoalesceAssign(T0 &value, T1 func)
```


| Parameter | Beskrivning |
| --- | --- |
| T0 | Värdetyp för LHS. |
| T1 | Typ av lambda som kapslar in RHS-uttrycket. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | T0\& | Värde på LHS. |
| funktion | T1 | RHS-uttryck. |

### ReturnValue

Om LHS‑värdet inte är null, returneras LHS, annars beräknas RHS‑uttrycket och resultatet returneras.

## Se även

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
