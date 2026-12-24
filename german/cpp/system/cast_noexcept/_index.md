---
title: "Methode System::Cast_noexcept"
linktitle: "Cast_noexcept"
second_title: "Aspose.Font für C++"
description: "Methode System::Cast_noexcept. Führt einen Cast auf SmartPtr-Objekten in C++ durch."
type: docs
weight: 16800
url: /de/cpp/system/cast_noexcept/
---
## System::Cast_noexcept method


Führt einen Cast auf [SmartPtr](../smartptr/) Objekten durch.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast_noexcept(SmartPtr<TFrom> const &obj)
```


| Parameter | Beschreibung |
| --- | --- |
| TTo | Ziel-Pointee-Typ. |
| TFrom | Quell-Pointee-Typ. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Quellzeiger. |

### ReturnValue

Gibt das Cast‑Ergebnis zurück, wenn der Cast erlaubt ist, sonst nullptr.

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
