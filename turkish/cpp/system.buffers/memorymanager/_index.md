---
title: "System::Buffers::MemoryManager sınıfı"
linktitle: "MemoryManager"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::MemoryManager sınıfı. C++'ta bellek bloklarını yönetmek için bir soyutlama sağlar."
type: docs
weight: 600
url: /tr/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Bellek bloklarını yönetmek için bir soyutlama sağlar.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Parametre | Açıklama |
| --- | --- |
| T | Bellekteki öğelerin tipi. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Dispose](./dispose/)() override | Bellek yöneticisini yok eder ve tuttuğu tüm kaynakları serbest bırakır. |
| virtual [get_Memory](./get_memory/)() | Bir [Memory<T>](../../system/memory/) döndürür. |
| virtual [GetSpan](./getspan/)() | Temel belleği saran bir span döndürür. |
| virtual [Pin](./pin/)(int32_t) | Adresinin alınabilmesi için sabitlenmiş belleğe bir işaretçi döndürür. |
| virtual [Unpin](./unpin/)() | Belleğin tekrar taşınabileceğini gösterir; daha önce sabitlenmiş belleği sabitlemeyi kaldırır. |

## Ayrıca Bakınız

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
