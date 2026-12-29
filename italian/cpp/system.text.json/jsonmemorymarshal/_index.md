---
title: "classe System::Text::Json::JsonMemoryMarshal"
linktitle: "JsonMemoryMarshal"
second_title: "Aspose.Font per C++"
description: "classe System::Text::Json::JsonMemoryMarshal. Helper di marshalling di byte-span utilizzati dall'implementazione del lettore/scrittore JSON in C++."
type: docs
weight: 1100
url: /it/cpp/system.text.json/jsonmemorymarshal/
---
## JsonMemoryMarshal class


Helper di marshalling per byte-span usati dall'implementazione del lettore/scrittore JSON.

```cpp
class JsonMemoryMarshal
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [Cast](./cast/)(const ReadOnlySpan\<TFrom\>\&) | Esegue il cast di uno span di sola lettura di un tipo primitivo TFrom a un altro tipo primitivo TTo. |
| static [Read](./read/)(const ReadOnlySpan\<uint8_t\>\&) | Legge un valore di tipo T dall'inizio dello span di byte specificato. |
| static [Read](./read/)(const Span\<uint8_t\>\&) | Legge un valore di tipo T dall'inizio dello span di byte specificato. |
| static [Write](./write/)(const Span\<uint8_t\>\&, T\&) | Scrive un valore di tipo T all'inizio dell'intervallo di byte specificato. |
## Vedi anche

* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
