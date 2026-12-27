---
title: "Método System::CastEnumeratorTo"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font para C++"
description: "Método System::CastEnumeratorTo. Realiza una conversión de tipo del enumerador al convertir explícitamente el tipo de cada elemento sobre el cual itera el enumerador fuente en C++."
type: docs
weight: 17100
url: /es/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


Realiza una conversión de tipo del enumerador al convertir explícitamente el tipo de cada elemento sobre el cual itera el enumerador fuente.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| Parámetro | Descripción |
| --- | --- |
| From | Argumento de tipo del enumerador a convertir |
| To | Argumento de tipo del enumerador resultante |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| enumerador | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | Enumerador para convertir |

## Ver también

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
