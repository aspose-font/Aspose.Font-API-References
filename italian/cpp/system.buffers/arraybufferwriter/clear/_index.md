---
title: "Metodo System::Buffers::ArrayBufferWriter::Clear"
linktitle: "Cancella"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::ArrayBufferWriter::Clear. Cancella i dati scritti nel buffer sottostante in C++."
type: docs
weight: 300
url: /it/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Cancella i dati scritti nel buffer sottostante.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Osservazioni



È necessario reimpostare o cancellare il [ArrayBufferWriter](../) prima di tentare di riutilizzarlo.

Il metodo ResetWrittenCount è più veloce poiché imposta a zero solo l'indice dello scrittore, mentre il metodo Clear azzera inoltre il contenuto del buffer sottostante.

## Vedi anche

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
