---
title: "System::Buffers::ArrayPool classe"
linktitle: "ArrayPool"
second_title: "Aspose.Font per C++"
description: "System::Buffers::ArrayPool classe. Fornisce un pool thread-safe per riutilizzare istanze di array gestiti (ArrayPtr<T>) in C++."
type: docs
weight: 200
url: /it/cpp/system.buffers/arraypool/
---
## ArrayPool class


Fornisce un pool thread-safe per riutilizzare istanze di array gestiti ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi contenuti negli array in pool. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Crea un'istanza di [ArrayPool](./). |
| static [Create](./create/)(int32_t, int32_t) | Crea una nuova istanza di pool con opzioni di configurazione personalizzate. |
| static [get_Shared](./get_shared/)() | Recupera l'istanza del pool condiviso a livello di processo. L'istanza viene creata pigramente al primo accesso e configurata con le opzioni predefinite. |
| [Rent](./rent/)(int32_t) | Ottiene un buffer lungo almeno **minimumLength**. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Restituisce un buffer precedentemente noleggiato al pool. |

## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
