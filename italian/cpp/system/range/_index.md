---
title: "classe System::Range"
linktitle: "Range"
second_title: "Aspose.Font per C++"
description: "classe System::Range. Rappresenta un intervallo con un indice di inizio e fine. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe System::SmartPtr per gestire oggetti di questo tipo in C++."
type: docs
weight: 5900
url: /it/cpp/system/range/
---
## Range class


Rappresenta un intervallo con un indice di inizio e fine. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe [System::SmartPtr](../smartptr/) per gestire oggetti di questo tipo.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | Crea un intervallo che inizia all'inizio della collezione e termina all'indice finale specificato. |
| [Equals](./equals/)(const Range\&) const | Determina se l'intervallo corrente è uguale all'intervallo specificato. |
| static [get_All](./get_all/)() | Restituisce un [Range](./) che rappresenta l'intera collezione. |
| [get_End](./get_end/)() const | Ottiene l'indice End. |
| [get_Start](./get_start/)() const | Ottiene l'indice Start. |
| [GetHashCode](./gethashcode/)() const | Restituisce un codice hash per l'intervallo corrente. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | Calcola l'offset di inizio a base zero e la lunghezza per la lunghezza della collezione specificata. |
| [Range](./range/)() | Costruisce un intervallo vuoto. |
| [Range](./range/)(const Index\&, const Index\&) | Costruisce un [Range](./) dagli indici start e end specificati. |
| static [StartAt](./startat/)(const Index\&) | Crea un intervallo che inizia dall'indice start specificato e si estende fino alla fine della collezione. |
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
