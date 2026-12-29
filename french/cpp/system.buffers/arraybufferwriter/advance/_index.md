---
title: "Méthode System::Buffers::ArrayBufferWriter::Advance"
linktitle: "Advance"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::ArrayBufferWriter::Advance. Informe l’écrivain que la quantité de données a été écrite dans le Span/Memory de sortie en C++."
type: docs
weight: 200
url: /fr/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Notifie le writer que **count** quantité de données a été écrite dans le Span/Memory de sortie.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| count | int32_t | Le nombre d’éléments qui ont été écrits. |
## Remarques



Vous devez demander un nouveau tampon après avoir appelé Advance pour continuer à écrire davantage de données et vous ne pouvez pas écrire dans un tampon déjà acquis.

## Voir aussi

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
