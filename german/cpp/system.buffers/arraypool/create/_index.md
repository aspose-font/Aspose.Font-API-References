---
title: "System::Buffers::ArrayPool::Create Methode"
linktitle: "Create"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayPool::Create Methode. Erstellt eine neue Pool-Instanz mit benutzerdefinierten Konfigurationsoptionen in C++."
type: docs
weight: 400
url: /de/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Erstellt eine neue Pool-Instanz mit benutzerdefinierten Konfigurationsoptionen.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| maxArrayLength | int32_t | Die maximale Array-Länge, die gepoolt werden darf. |
| maxArraysPerBucket | int32_t | Die maximale Anzahl von Arrays, die in jedem Bucket gehalten werden. |

### ReturnValue

Ein [ArrayPool](../) mit der angegebenen Konfiguration.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
