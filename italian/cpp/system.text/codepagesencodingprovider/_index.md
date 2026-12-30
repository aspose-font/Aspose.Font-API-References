---
title: "classe System::Text::CodePagesEncodingProvider"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font per C++"
description: "classe System::Text::CodePagesEncodingProvider. Rappresenta un provider di codifica che fornisce codifiche per pagine di codice specifiche in C++."
type: docs
weight: 200
url: /it/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Rappresenta un provider di codifica che fornisce codifiche per pagine di codice specifiche.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [get_Instance](./get_instance/)() | Ottiene l'istanza singleton di [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Restituisce la codifica associata al nome specificato. |
| [GetEncoding](./getencoding/)(int) override | Restituisce la codifica associata all'identificatore di pagina di codice specificato. |
## Osservazioni


Questa classe è tipicamente usata per registrare e recuperare codifiche per le pagine di codice [Windows](../../system.windows/) (ad es., Windows-1252, ISO-8859-1) che non sono supportate di default nella classe standard [Encoding](../encoding/) e che altrimenti sono disponibili solo nel .NET Framework desktop.
## Vedi anche

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
