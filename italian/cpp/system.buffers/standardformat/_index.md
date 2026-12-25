---
title: "System::Buffers::StandardFormat class"
linktitle: "StandardFormat"
second_title: "Aspose.Font per C++"
description: "Classe System::Buffers::StandardFormat. Rappresenta un specificatore di formato standard con precisione opzionale. Avvolge un simbolo di formato (un singolo carattere, ad es. ''D'', ''X'', ''O'' o ''\\\\0'' per il formato predefinito) e una precisione opzionale nell'intervallo [0, 99]. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe System::SmartPtr per gestire oggetti di questo tipo in C++."
type: docs
weight: 1000
url: /it/cpp/system.buffers/standardformat/
---
## StandardFormat class


Rappresenta un specificatore di formato standard con precisione opzionale. Avvolge un simbolo di formato (un singolo carattere, ad es. 'D', 'X', 'O' o '\\0' per il formato predefinito) e una precisione opzionale nell'intervallo [0, 99]. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe [System::SmartPtr](../../system/smartptr/) per gestire oggetti di questo tipo.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Determina se l'istanza corrente è uguale a quella specificata. |
| [get_Format](./get_format/)() const | Restituisce il simbolo di formato standard. |
| [get_IsDefault](./get_isdefault/)() const | Determina se questa istanza rappresenta il formato predefinito. |
| [get_Precision](./get_precision/)() const | Restituisce la precisione (numero di cifre) per questo formato, o NoPrecision se assente. |
| [GetHashCode](./gethashcode/)() const | Restituisce un codice hash per l'attuale [StandardFormat](./). |
| [StandardFormat](./standardformat/)() | Crea un [StandardFormat](./) predefinito che rappresenta il formato predefinito. |
| explicit [StandardFormat](./standardformat/)(char_t) | Crea un [StandardFormat](./) con il simbolo di formato specificato e senza precisione. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Crea un [StandardFormat](./) con il simbolo di formato specificato e precisione. |
| [ToString](./tostring/)() const | Restituisce una rappresentazione stringa dell'attuale [StandardFormat](./). Le istanze del formato predefinito sono rappresentate come "default"; altrimenti la rappresentazione è il simbolo di formato eventualmente seguito dalla precisione, ad es. "X", "X4", "O". |
## Campi

| Campo | Descrizione |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Il simbolo usato per rappresentare il formato predefinito. Un'istanza il cui Formato è uguale a questo valore (e la cui Precisione è NoPrecision) è considerata predefinita. |
| static constexpr [NoPrecision](./noprecision/) | Il valore massimo di precisione che può essere specificato. Una precisione pari a questo valore indica "nessuna precisione esplicita". |
## Vedi anche

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
