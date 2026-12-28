---
title: "System::Buffers::ArrayPool::Create metod"
linktitle: "Create"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayPool::Create metod. Skapar en ny pool‑instans med anpassade konfigurationsalternativ i C++."
type: docs
weight: 400
url: /sv/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Skapar en ny pool-instans med anpassade konfigurationsalternativ.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| maxArrayLength | int32_t | Det maximala array‑längden som kan poolas. |
| maxArraysPerBucket | int32_t | Det maximala antalet arrayer som hålls i varje behållare. |

### ReturnValue

En [ArrayPool](../) med den angivna konfigurationen.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
