---
title: "System::ObjectExt::CoalesceVoid-metod"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font för C++"
description: "System::ObjectExt::CoalesceVoid-metod. Implementering av ''??''-operatorn för fallet då högra delen returnerar void (den kastar till exempel) i C++."
type: docs
weight: 800
url: /sv/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Implementation av '??'-operator när högra delen returnerar void (den kastar till exempel).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Parameter | Beskrivning |
| --- | --- |
| T0 | Värdetyp för LHS. |
| T1 | Typ av lambda som kapslar in RHS-uttrycket. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | T0 | Värde på LHS. |
| funktion | T1 | RHS-uttryck. |

### ReturnValue

Utför func när värdet är nullptr och returnerar värdet.

## Se även

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
