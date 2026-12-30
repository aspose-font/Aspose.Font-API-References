---
title: "Metodo System::Buffers::ArrayBufferWriter::Advance"
linktitle: "Advance"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::ArrayBufferWriter::Advance. Notifica allo scrittore che una certa quantità di dati è stata scritta nello Span/Memory di output in C++."
type: docs
weight: 200
url: /it/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Notifica allo scrittore che è stata scritta una quantità di dati pari a **count** nello Span/Memory di output.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| count | int32_t | Il numero di elementi che sono stati scritti. |
## Osservazioni



È necessario richiedere un nuovo buffer dopo aver chiamato Advance per continuare a scrivere altri dati e non è possibile scrivere su un buffer precedentemente acquisito.

## Vedi anche

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
