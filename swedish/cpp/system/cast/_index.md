---
title: "System::Cast metod"
linktitle: "Cast"
second_title: "Aspose.Font för C++"
description: "System::Cast metod. Utför typkonvertering på SmartPtr-objekt i C++."
type: docs
weight: 16700
url: /sv/cpp/system/cast/
---
## System::Cast method


Utför typkonvertering på [SmartPtr](../smartptr/) objekt.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast(SmartPtr<TFrom> const &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| TTo | Målets pekartyp. |
| TFrom | Källans pekartyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Källpekare. |

### ReturnValue

Kasta resultatet om kastet är tillåtet.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
