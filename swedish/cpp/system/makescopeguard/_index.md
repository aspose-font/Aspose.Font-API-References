---
title: "System::MakeScopeGuard metod"
linktitle: "SkapaScopeGuard"
second_title: "Aspose.Font för C++"
description: "System::MakeScopeGuard metod. En fabrikfunktion som skapar instanser av ScopedGuard‑klassen i C++."
type: docs
weight: 26600
url: /sv/cpp/system/makescopeguard/
---
## System::MakeScopeGuard method


En fabrikfunktion som skapar instanser av ScopedGuard‑klassen.

```cpp
template<typename F> ScopeGuard<F> System::MakeScopeGuard(F f)
```


| Parameter | Beskrivning |
| --- | --- |
| Den | typ av funktionsobjektet som ska anropas av det konstruerade ScopedGuard‑objektet |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| f | F | Funktionsobjektet som ska skickas till ScopedGuard‑klassens konstruktor. |

### ReturnValue

En ny instans av ScopedGuard‑klassen

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
