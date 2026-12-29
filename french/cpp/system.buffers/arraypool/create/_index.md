---
title: "System::Buffers::ArrayPool::Create méthode"
linktitle: "Create"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::ArrayPool::Create. Crée une nouvelle instance de pool avec des options de configuration personnalisées en C++."
type: docs
weight: 400
url: /fr/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Crée une nouvelle instance de pool avec des options de configuration personnalisées.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| maxArrayLength | int32_t | Longueur maximale du tableau pouvant être mis en pool. |
| maxArraysPerBucket | int32_t | Nombre maximal de tableaux conservés dans chaque compartiment. |

### ReturnValue

Un [ArrayPool](../) avec la configuration spécifiée.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
