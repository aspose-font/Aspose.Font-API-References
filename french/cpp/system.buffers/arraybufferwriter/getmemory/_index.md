---
title: "Méthode System::Buffers::ArrayBufferWriter::GetMemory"
linktitle: "GetMemory"
second_title: "Aspose.Font pour C++"
description: "System::Buffers::ArrayBufferWriter::GetMemory méthode. Retourne un Memory à écrire qui a au moins la longueur demandée (spécifiée par sizeHint). Si aucun sizeHint n'est fourni (ou qu'il est égal à 0), un tampon non vide est retourné en C++."
type: docs
weight: 900
url: /fr/cpp/system.buffers/arraybufferwriter/getmemory/
---
## ArrayBufferWriter::GetMemory method


Retourne un [Memory](../../../system/memory/) à écrire qui a au moins la longueur demandée (spécifiée par **sizeHint**). Si aucun **sizeHint** n'est fourni (ou qu'il est égal à 0), un tampon non vide est retourné.

```cpp
Memory<T> System::Buffers::ArrayBufferWriter<T>::GetMemory(int32_t sizeHint=0) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| sizeHint | int32_t | Le nombre minimum d'éléments qui doivent être disponibles. |

### ReturnValue

Un [Memory](../../../system/memory/) qui peut être écrit.
## Remarques



Cela ne renverra jamais un [Memory](../../../system/memory/) vide.

Il n'y a aucune garantie que des appels successifs renvoient le même tampon ou un tampon de même taille.

Vous devez demander un nouveau tampon après avoir appelé Advance pour continuer à écrire davantage de données et vous ne pouvez pas écrire dans un tampon déjà acquis.

## Voir aussi

* Class [Memory](../../../system/memory/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
