---
title: "System::ForceStaticCast metod"
linktitle: "ForceStaticCast"
second_title: "Aspose.Font för C++"
description: "System::ForceStaticCast metod. Utför riktig statisk kastning på SmartPtr-objekt i C++."
type: docs
weight: 22000
url: /sv/cpp/system/forcestaticcast/
---
## System::ForceStaticCast method


Utför riktig statisk kastning på [SmartPtr](../smartptr/)-objekt.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ForceStaticCast(SmartPtr<TFrom> const &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| TTo | Målets pekartyp. |
| TFrom | Källans pekartyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Källpekare. |

### ReturnValue

Kasta resultatet om kastet är tillåtet, annars är beteendet odefinierat.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
