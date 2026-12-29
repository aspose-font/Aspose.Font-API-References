---
title: "System::CastEnumeratorTo-Methode"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font für C++"
description: "System::CastEnumeratorTo-Methode. Führt einen Typumwandlung des Enumerators durch, indem der Typ jedes Elements, über das der Quellenumerator in C++ iteriert, explizit gecastet wird."
type: docs
weight: 17100
url: /de/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


Führt einen Typumwandlung des Enumerators durch, indem der Typ jedes Elements, über das der Quellenumerator iteriert, explizit gecastet wird.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| Parameter | Beschreibung |
| --- | --- |
| From | Typargument des zu castenden Enumerators |
| Zu | Typargument des resultierenden Enumerators |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Enumerator | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | Enumerator zum Casten |

## Siehe auch

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
