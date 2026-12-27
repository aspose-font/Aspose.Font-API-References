---
title: "System::Default método"
linktitle: "Default"
second_title: "Aspose.Font para C++"
description: "System::Default método. Devuelve la referencia a la única instancia construida por defecto del tipo sin excepción en C++."
type: docs
weight: 17800
url: /es/cpp/system/default/
---
## System::Default() method


Devuelve la referencia a la única instancia construida por defecto del tipo sin excepción.

```cpp
template<typename T> std::enable_if<!IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo cuya instancia se devuelve |

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Default() method


Devuelve la referencia a la única instancia construida por defecto del tipo de excepción.

```cpp
template<typename T> std::enable_if<IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo cuya instancia se devuelve |

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
