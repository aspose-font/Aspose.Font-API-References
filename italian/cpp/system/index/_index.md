---
title: "System::Index classe"
linktitle: "Index"
second_title: "Aspose.Font per C++"
description: "System::Index classe. Rappresenta un indice in una collezione. L'indice può essere dall'inizio o dalla fine. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe System::SmartPtr per gestire oggetti di questo tipo in C++."
type: docs
weight: 4300
url: /it/cpp/system/index/
---
## Index class


Rappresenta un indice in una collezione. L'indice può essere dall'inizio o dalla fine. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe [System::SmartPtr](../smartptr/) per gestire oggetti di questo tipo.

```cpp
class Index : public System::Details::BoxableObjectBase
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | Determina se l'istanza corrente e il [Index](./) specificato rappresentano la stessa posizione. |
| static [FromEnd](./fromend/)(int32_t) | Crea un [Index](./) relativo alla fine della collezione. |
| static [get_End](./get_end/)() | Ottiene un oggetto [Index](./) che rappresenta la fine di una collezione. |
| [get_IsFromEnd](./get_isfromend/)() const | Ottiene un valore che indica se l'indice è dalla fine. |
| static [get_Start](./get_start/)() | Ottiene un oggetto [Index](./) che rappresenta l'inizio di una collezione. |
| [get_Value](./get_value/)() const | Ottiene il valore dell'indice. |
| [GetHashCode](./gethashcode/)() const | Restituisce un codice hash per l'indice corrente. |
| [GetOffset](./getoffset/)(int32_t) const | Converte il corrente [Index](./) in uno spostamento dall'inizio di una collezione con la lunghezza specificata. |
| [Index](./index/)() | Costruisce un'istanza che rappresenta l'inizio di una collezione. |
| [Index](./index/)(int32_t) | Costruisce un'istanza che rappresenta la posizione specificata dall'inizio di una collezione. |
| [Index](./index/)(int32_t, bool) | Costruisce un'istanza che rappresenta l'indice specificato. |
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
