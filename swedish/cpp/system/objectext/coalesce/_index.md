---
title: "System::ObjectExt::Coalesce‑metod"
linktitle: "Coalesce"
second_title: "Aspose.Font för C++"
description: "System::ObjectExt::Coalesce‑metod. Implementation av ''??''‑operatorns översättning för nullable‑typer i C++."
type: docs
weight: 500
url: /sv/cpp/system/objectext/coalesce/
---
## ObjectExt::Coalesce(System::Nullable\<T0\>, T1) method


Implementation av '??'-operatoröversättning för nullable-typer.

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::Coalesce(System::Nullable<T0> value, T1 func)
```


| Parameter | Beskrivning |
| --- | --- |
| T0 | Värdetyp för LHS. |
| T1 | Typ av lambda som kapslar in RHS-uttrycket. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | System::Nullable\<T0\> | Värde på LHS. |
| funktion | T1 | RHS-uttryck. |

### ReturnValue

Om LHS‑värdet inte är null, returneras LHS, annars beräknas RHS‑uttrycket och resultatet returneras.

## Se även

* Class [Nullable](../../nullable/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Coalesce(T0, T1) method


Implementation av '??'-operatoröversättning för icke-nullbara typer.

```cpp
template<typename T0,typename T1> static auto System::ObjectExt::Coalesce(T0 value, T1 func)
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

Om LHS‑värdet inte är null, returneras LHS, annars beräknas RHS‑uttrycket och resultatet returneras.

## Se även

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
