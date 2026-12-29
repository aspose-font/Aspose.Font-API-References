---
title: "System::MakeWeakPtr metod"
linktitle: "SkapaWeakPtr"
second_title: "Aspose.Font för C++"
description: "System::MakeWeakPtr metod. Konverterar rå pekare till svag pekare. Överlagring för const-pekare. Användbar t.ex. när ''this''-variabeln används i C#-metoder som översätts till const i C++."
type: docs
weight: 27200
url: /sv/cpp/system/makeweakptr/
---
## System::MakeWeakPtr(const X *) method


Konverterar rå pekare till svag pekare. Överlagring för const-pekare. Användbar t.ex. när 'this'-variabeln används i C#-metoder som översätts till const.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(const X *p)
```


| Parameter | Beskrivning |
| --- | --- |
| X | Pointee-typ. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| p | const X * | Rå pekare till objekt. |

### ReturnValue

Svag smartpekare till objekt.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeWeakPtr(X *) method


Konverterar rå pekare till svag pekare.

```cpp
template<class X> SmartPtr<X> System::MakeWeakPtr(X *p)
```


| Parameter | Beskrivning |
| --- | --- |
| X | Pointee-typ. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| p | X * | Rå pekare till objekt. |

### ReturnValue

Svag smartpekare till objekt.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
