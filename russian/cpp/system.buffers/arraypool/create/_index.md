---
title: "System::Buffers::ArrayPool::Create method"
linktitle: "Create"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::ArrayPool::Create. Создает новый экземпляр пула с пользовательскими параметрами конфигурации в C++."
type: docs
weight: 400
url: /ru/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Создаёт новый экземпляр пула с пользовательскими параметрами конфигурации.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| maxArrayLength | int32_t | Максимальная длина массива, который может быть помещён в пул. |
| maxArraysPerBucket | int32_t | Максимальное количество массивов, хранящихся в каждом бакете. |

### ReturnValue

Экземпляр [ArrayPool](../) с указанной конфигурацией.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
