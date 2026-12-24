---
title: "Classe System::Buffers::ArrayBufferWriter"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::ArrayBufferWriter. Représente un puits de sortie basé sur le tas et sur un tableau, dans lequel les données peuvent être écrites en C++."
type: docs
weight: 100
url: /fr/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Représente un puits de sortie basé sur le tas et soutenu par un tableau, dans lequel les données peuvent être écrites.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments détenus par le writer. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifie le writer que **count** quantité de données a été écrite dans le Span/Memory de sortie. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Crée une instance d'un [ArrayBufferWriter](./), dans laquelle les données peuvent être écrites, avec la capacité initiale par défaut. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Crée une instance d'un [ArrayBufferWriter](./), dans laquelle les données peuvent être écrites, avec une capacité initiale spécifiée. |
| [Clear](./clear/)() | Efface les données écrites dans le tampon sous-jacent. |
| [get_Capacity](./get_capacity/)() const | Renvoie la quantité totale d'espace dans le tampon sous-jacent. |
| [get_FreeCapacity](./get_freecapacity/)() const | Renvoie la quantité d'espace disponible qui peut encore être écrite sans forcer le tampon sous-jacent à croître. |
| [get_WrittenCount](./get_writtencount/)() const | Renvoie la quantité de données écrites dans le tampon sous-jacent jusqu'à présent. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Renvoie les données écrites dans le tampon sous-jacent jusqu'à présent, sous forme de [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | Renvoie les données écrites dans le tampon sous-jacent jusqu'à présent, sous forme de [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | Renvoie un [Memory](../../system/memory/) à écrire qui a au moins la longueur demandée (spécifiée par **sizeHint**). Si aucun **sizeHint** n'est fourni (ou s'il est égal à 0), un tampon non vide est renvoyé. |
| [GetSpan](./getspan/)(int32_t) override | Renvoie un [Span](../../system/span/) à écrire qui a au moins la longueur demandée (spécifiée par **sizeHint**). Si aucun **sizeHint** n'est fourni (ou s'il est égal à 0), un tampon non vide est renvoyé. |
| [ResetWrittenCount](./resetwrittencount/)() | Réinitialise les données écrites dans le tampon sous-jacent sans mettre son contenu à zéro. |

## Voir aussi

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
