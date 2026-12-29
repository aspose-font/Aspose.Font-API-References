---
title: "System::ConstCast-metod"
linktitle: "ConstCast"
second_title: "Aspose.Font för C++"
description: "System::ConstCast-metod. Slut på föråldrade kast i C++."
type: docs
weight: 17600
url: /sv/cpp/system/constcast/
---
## System::ConstCast method


Slut på föråldrade kast.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ConstCast(const SmartPtr<TFrom> &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| TTo | Målets pekartyp. |
| TFrom | Källans pekartyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const SmartPtr\<TFrom\>\& | Källpekare. |

### ReturnValue

Kastresultat om kastet är tillåtet eller nullptr annars.
## Anmärkningar


Utför const-cast på [SmartPtr](../smartptr/) objekt.
## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
