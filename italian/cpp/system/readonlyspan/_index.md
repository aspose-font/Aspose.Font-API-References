---
title: "Classe System::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font per C++"
description: "Classe System::ReadOnlySpan. Inoltra per l'uso all'interno della classe Span in C++."
type: docs
weight: 6100
url: /it/cpp/system/readonlyspan/
---
## ReadOnlySpan class


Inoltra per l'uso all'interno della classe [Span](../span/).

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo di elementi nello span. Questa classe fornisce un modo tipizzato per lavorare con sequenze contigue di oggetti in modalità sola lettura. Può essere usata per avvolgere array, array stack o puntatori grezzi mantenendo il controllo dei limiti. Il [ReadOnlySpan](./) non possiede la memoria a cui punta - è solo una vista sulla memoria esistente. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Costruisce uno span di sola lettura vuoto. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Costruisce uno span di sola lettura da uno span regolare. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Costruisce uno span di sola lettura da un letterale di stringa. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Converte un array in un [ReadOnlySpan](./). |
## Osservazioni


Rappresenta una regione contigua di sola lettura di memoria arbitraria.

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
