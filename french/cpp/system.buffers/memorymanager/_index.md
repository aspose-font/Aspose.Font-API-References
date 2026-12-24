---
title: "Classe System::Buffers::MemoryManager"
linktitle: "MemoryManager"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::MemoryManager. Fournit une abstraction pour la gestion des blocs de mémoire en C++."
type: docs
weight: 600
url: /fr/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Fournit une abstraction pour la gestion des blocs de mémoire.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments dans la mémoire. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [Dispose](./dispose/)() override | Dispose du gestionnaire de mémoire et libère toutes les ressources qu'il détient. |
| virtual [get_Memory](./get_memory/)() | Renvoie un [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | Renvoie un span enveloppant la mémoire sous-jacente. |
| virtual [Pin](./pin/)(int32_t) | Renvoie un handle vers la mémoire qui a été épinglée afin que son adresse puisse être obtenue. |
| virtual [Unpin](./unpin/)() | Indique que la mémoire peut être déplacée à nouveau ; désépingle la mémoire précédemment épinglée. |

## Voir aussi

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
