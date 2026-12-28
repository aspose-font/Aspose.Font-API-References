---
title: "System::BuildObject method"
linktitle: "BuildObject"
second_title: "Aspose.Font för C++"
description: "System::BuildObject-metoden. Skapa ett objekt med delat ägande i C++."
type: docs
weight: 16600
url: /sv/cpp/system/buildobject/
---
## System::BuildObject method


Skapa ett objekt med delat ägande.

```cpp
template<typename T,typename...> Details::ObjectBuilder<T, SharedPtr<T>> System::BuildObject(Args &&... args)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typ av objekt att skapa |
| Args | Argumenttyper för objektkonstruktion |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| args | Args\&&... | Argument att vidarebefordra till objektkonstruktorn |

### ReturnValue

ObjectBuilder konfigurerad för konstruktion av delad pekare
## Anmärkningar



Skapar en [SharedPtr<T>](../sharedptr/) och returnerar en byggare för den.
[Object](../object/) construction must be finished with [Get()](../get/) call 

## Se även

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
