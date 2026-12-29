---
title: "metodo System::MakeSharedPtr"
linktitle: "CreaPtrCondiviso"
second_title: "Aspose.Font per C++"
description: "metodo System::MakeSharedPtr. Converte un puntatore grezzo in smart pointer. Sovraccarico per puntatori const. Utile, per esempio, quando si utilizza la variabile ''this'' nei metodi C# tradotti come const in C++."
type: docs
weight: 26700
url: /it/cpp/system/makesharedptr/
---
## System::MakeSharedPtr(const X *) method


Converte un puntatore grezzo in smart pointer. Sovraccarico per puntatori const. Utile, per esempio, quando si utilizza la variabile 'this' nei metodi C# tradotti come const.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(const X *p)
```


| Parametro | Descrizione |
| --- | --- |
| X | Tipo puntato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| p | const X * | Puntatore grezzo a oggetto. |

### ReturnValue

Smart pointer condiviso all'oggetto.

## Vedi anche

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeSharedPtr(X *) method


Converte un puntatore grezzo in smart pointer.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(X *p)
```


| Parametro | Descrizione |
| --- | --- |
| X | Tipo puntato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| p | X * | Puntatore grezzo a oggetto. |

### ReturnValue

Smart pointer condiviso all'oggetto.

## Vedi anche

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
