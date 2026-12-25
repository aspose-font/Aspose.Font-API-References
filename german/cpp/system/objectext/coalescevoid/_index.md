---
title: "Methode System::ObjectExt::CoalesceVoid"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font für C++"
description: "System::ObjectExt::CoalesceVoid Methode. Implementierung des ''??'' Operators für den Fall, dass der rechte Teil void zurückgibt (er wirft beispielsweise) in C++."
type: docs
weight: 800
url: /de/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Implementierung des '??'-Operators für den Fall, dass der rechte Teil void zurückgibt (wirft er zum Beispiel).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Parameter | Beschreibung |
| --- | --- |
| T0 | LHS-Werttyp. |
| T1 | Typ der Lambda, die den RHS-Ausdruck kapselt. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | T0 | LHS-Wert. |
| func | T1 | RHS-Ausdruck. |

### ReturnValue

Führt func aus, wenn der Wert nullptr ist, und gibt den Wert zurück.

## Siehe auch

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
