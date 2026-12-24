---
title: "System::Buffers::ArrayBufferWriter::GetSpan méthode"
linktitle: "GetSpan"
second_title: "Aspose.Font pour C++"
description: "System::Buffers::ArrayBufferWriter::GetSpan méthode. Retourne un Span à écrire qui a au moins la longueur demandée (spécifiée par sizeHint). Si aucun sizeHint n'est fourni (ou qu'il est égal à 0), un tampon non vide est retourné en C++."
type: docs
weight: 1000
url: /fr/cpp/system.buffers/arraybufferwriter/getspan/
---
## ArrayBufferWriter::GetSpan method


Retourne un [Span](../../../system/span/) à écrire qui a au moins la longueur demandée (spécifiée par **sizeHint**). Si aucun **sizeHint** n'est fourni (ou qu'il est égal à 0), un tampon non vide est retourné.

```cpp
Span<T> System::Buffers::ArrayBufferWriter<T>::GetSpan(int32_t sizeHint=0) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| sizeHint | int32_t | Le nombre minimum d'éléments qui doivent être disponibles. |

### ReturnValue

Un [Span](../../../system/span/) qui peut être écrit.
## Remarques



Cela ne renverra jamais un [Span](../../../system/span/) vide.

Il n'y a aucune garantie que des appels successifs renvoient le même tampon ou un tampon de même taille.

Vous devez demander un nouveau tampon après avoir appelé Advance pour continuer à écrire davantage de données et vous ne pouvez pas écrire dans un tampon déjà acquis.

## Voir aussi

* Class [Span](../../../system/span/)
* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
