---
title: "Método System::ForceStaticCast"
linktitle: "ForceStaticCast"
second_title: "Aspose.Font para C++"
description: "Método System::ForceStaticCast. Realiza un cast estático real sobre objetos SmartPtr en C++."
type: docs
weight: 22000
url: /es/cpp/system/forcestaticcast/
---
## System::ForceStaticCast method


Realiza un cast estático real sobre objetos [SmartPtr](../smartptr/).

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ForceStaticCast(SmartPtr<TFrom> const &obj)
```


| Parámetro | Descripción |
| --- | --- |
| TTo | Tipo del apuntado objetivo. |
| TFrom | Tipo del apuntado origen. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Puntero de origen. |

### ReturnValue

Resultado del cast si el cast está permitido; de lo contrario, el comportamiento es indefinido.

## Ver también

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
