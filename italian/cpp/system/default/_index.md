---
title: "System::Default metodo"
linktitle: "Default"
second_title: "Aspose.Font per C++"
description: "System::Default metodo. Restituisce il riferimento all'unica istanza costruita di default del tipo non-eccezione in C++."
type: docs
weight: 17800
url: /it/cpp/system/default/
---
## System::Default() method


Restituisce il riferimento all'unica istanza costruita di default del tipo non-eccezione.

```cpp
template<typename T> std::enable_if<!IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo la cui istanza è restituita |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Default() method


Restituisce il riferimento all'unica istanza creata con costruttore predefinito del tipo di eccezione.

```cpp
template<typename T> std::enable_if<IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo la cui istanza è restituita |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
