---
title: "Metoden System::MakeObject"
linktitle: "SkapaObjekt"
second_title: "Aspose.Font för C++"
description: "Metoden System::MakeObject. Skapar objekt på heapen och returnerar en shared pointer till det i C++."
type: docs
weight: 26400
url: /sv/cpp/system/makeobject/
---
## System::MakeObject(Args\&&...) method


Skapar objekt på heapen och returnerar en shared pointer till det.

```cpp
template<class T,class ...> std::enable_if<IsSmartPtr<T>::value, T>::type System::MakeObject(Args &&... args)
```


| Parameter | Beskrivning |
| --- | --- |
| T | [SmartPtr](../smartptr/) till klass att instansiera. |
| Args | Typer för konstruktörsargument. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| args | Args\&&... | Konstruktörsargument. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeObject(Args\&&...) method


Skapar objekt på heapen och returnerar en shared pointer till det.

```cpp
template<class T,class ...> std::enable_if<!IsSmartPtr<T>::value, SmartPtr<T>>::type System::MakeObject(Args &&... args)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Klass att instansiera. |
| Args | Typer för konstruktörsargument. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| args | Args\&&... | Konstruktörsargument. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## Se även

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
