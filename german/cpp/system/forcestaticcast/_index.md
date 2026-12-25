---
title: "System::ForceStaticCast method"
linktitle: "ForceStaticCast"
second_title: "Aspose.Font für C++"
description: "System::ForceStaticCast method. Führt ein echtes static cast auf SmartPtr-Objekten in C++ durch."
type: docs
weight: 22000
url: /de/cpp/system/forcestaticcast/
---
## System::ForceStaticCast method


Führt ein echtes static cast auf [SmartPtr](../smartptr/)-Objekten durch.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ForceStaticCast(SmartPtr<TFrom> const &obj)
```


| Parameter | Beschreibung |
| --- | --- |
| TTo | Ziel-Pointee-Typ. |
| TFrom | Quell-Pointee-Typ. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Quellzeiger. |

### ReturnValue

Gibt das Cast-Ergebnis zurück, wenn das Casten erlaubt ist, andernfalls ist das Verhalten undefiniert.

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
