---
title: "classe System::Span"
linktitle: "Span"
second_title: "Aspose.Font per C++"
description: "Classe System::Span. Rappresenta una regione contigua di memoria arbitraria simile a std::span di C++20 in C++."
type: docs
weight: 6600
url: /it/cpp/system/span/
---
## Span class


Rappresenta una regione contigua di memoria arbitraria simile a std::span di C++20.

```cpp
template<typename T>class Span : public System::Details::SpanCore<T, Span<T>, Span<T>>
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi nello span. Questa classe fornisce un modo type-safe per lavorare con sequenze contigue di oggetti. Può essere usata per avvolgere array, array sullo stack o puntatori grezzi mantenendo il controllo dei limiti. Lo [Span](./) non possiede la memoria a cui punta – è solo una vista sulla memoria esistente. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Clear](./clear/)() const | Cancella il contenuto dello span impostando tutti gli elementi al valore predefinito. |
| [Fill](./fill/)(const T\&) const | Riempie lo span con il valore specificato. |
| static [to_Span](./to_span/)(const typename BaseType::ArrayPtrT\&) | Converte un array in uno [Span](./). |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
