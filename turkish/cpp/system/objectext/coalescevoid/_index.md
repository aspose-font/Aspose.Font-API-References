---
title: "System::ObjectExt::CoalesceVoid yöntemi"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::CoalesceVoid yöntemi. C++'ta sağ taraf void döndürdüğünde (örneğin bir istisna fırlatır) ''??'' operatörünün uygulanması."
type: docs
weight: 800
url: /tr/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Sağ kısmın void döndürdüğü (örneğin bir istisna fırlattığı) durumlar için '??' operatörünün uygulanması.

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Parametre | Açıklama |
| --- | --- |
| T0 | LHS değer türü. |
| T1 | RHS ifadesini kapsülleyen lambda türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | T0 | LHS değeri. |
| func | T1 | RHS ifadesi. |

### ReturnValue

Değer nullptr olduğunda func'ı çalıştırır ve değeri döndürür.

## Ayrıca Bakınız

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
