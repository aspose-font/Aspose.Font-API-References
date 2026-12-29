---
title: "System::CovariantCast method"
linktitle: "CovariantCast"
second_title: "Aspose.Font para C++"
description: "Método System::CovariantCast. Realiza una conversión covariante de algún objeto a la interfaz covariante que implementa en C++."
type: docs
weight: 17700
url: /es/cpp/system/covariantcast/
---
## System::CovariantCast method


Realiza una conversión covariante de algún objeto a la interfaz covariante que implementa.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| Parámetro | Descripción |
| --- | --- |
| From | Tipo de la interfaz desde la cual convertir. |
| To | Tipo de la interfaz a la cual convertir. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| from | const From\& | [Object](../object/) que implementa la interfaz de tipo From desde la cual convertir. |

### ReturnValue

Adaptador proxy que implementa la interfaz To y almacena el objeto from en su interior.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
