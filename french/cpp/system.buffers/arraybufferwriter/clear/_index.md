---
title: "Méthode System::Buffers::ArrayBufferWriter::Clear"
linktitle: "Effacer"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::ArrayBufferWriter::Clear. Efface les données écrites dans le tampon sous-jacent en C++."
type: docs
weight: 300
url: /fr/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Efface les données écrites dans le tampon sous-jacent.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Remarques



Vous devez réinitialiser ou effacer le [ArrayBufferWriter](../) avant d’essayer de le réutiliser.

La méthode ResetWrittenCount est plus rapide car elle ne remet à zéro que l’index de l’écrivain, tandis que la méthode Clear remet également à zéro le contenu du tampon sous-jacent.

## Voir aussi

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
