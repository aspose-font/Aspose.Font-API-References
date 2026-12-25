---
title: "System::Buffers::SearchValues classe"
linktitle: "SearchValues"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::SearchValues. Fornisce un insieme immutabile e di sola lettura di valori ottimizzato per ricerche efficienti. I valori sono memorizzati in un hash set, quindi Contains() esegue una ricerca media O(1) in C++."
type: docs
weight: 900
url: /it/cpp/system.buffers/searchvalues/
---
## SearchValues class


Fornisce un insieme immutabile e di sola lettura di valori ottimizzato per ricerche efficienti. I valori sono memorizzati in un hash set, quindi [Contains()](./contains/) esegue una ricerca media O(1).

```cpp
template<typename T>class SearchValues : public System::Object
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo dei valori da cercare. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Contains](./contains/)(T) const | Determina se il valore specificato è contenuto nel set. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Crea un'istanza di [SearchValues](./) dal set di valori specificato. |
| [SearchValues](./searchvalues/)() | Costruisce un'istanza vuota di [SearchValues](./). |

## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
