---
title: "Metoden System::Cast_noexcept"
linktitle: "Cast_noexcept"
second_title: "Aspose.Font för C++"
description: "Metoden System::Cast_noexcept. Utför en cast på SmartPtr-objekt i C++."
type: docs
weight: 16800
url: /sv/cpp/system/cast_noexcept/
---
## System::Cast_noexcept method


Utför typkonvertering på [SmartPtr](../smartptr/) objekt.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast_noexcept(SmartPtr<TFrom> const &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| TTo | Målets pekartyp. |
| TFrom | Källans pekartyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Källpekare. |

### ReturnValue

Kastresultat om kastet är tillåtet eller nullptr annars.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
