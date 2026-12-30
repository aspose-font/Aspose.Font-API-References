---
title: "Classe System::Buffers::MemoryHandle"
linktitle: "MemoryHandle"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::MemoryHandle. Représente un handle vers un bloc de mémoire en C++."
type: docs
weight: 500
url: /fr/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Représente un handle vers un bloc de mémoire.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Libère les ressources détenues par le handle de mémoire. |
| [get_Pointer](./get_pointer/)() const | Obtient le pointeur mémoire brut associé à ce handle. |
| [MemoryHandle](./memoryhandle/)(void *) | Initialise une nouvelle instance du type [MemoryHandle](./). |
## Remarques


Ce type valeur encapsule un pointeur mémoire brut et fournit une abstraction de handle jetable. Il est utilisé pour représenter la propriété d'une région mémoire dans les API liées aux tampons. La gestion réelle de la mémoire (allocation et désallocation) n'est pas effectuée par ce type. Tous les objets sont immobiles en C++, il ne fait donc que contenir un pointeur vers le bloc de mémoire.
## Voir aussi

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
