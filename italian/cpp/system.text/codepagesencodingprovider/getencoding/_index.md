---
title: "System::Text::CodePagesEncodingProvider::GetEncoding metodo"
linktitle: "GetEncoding"
second_title: "Aspose.Font per C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding metodo. Ottiene la codifica associata al nome specificato in C++."
type: docs
weight: 200
url: /it/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Restituisce la codifica associata al nome specificato.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | const String\\& | Il nome della codifica da recuperare. |

### ReturnValue

Un puntatore condiviso all'oggetto [Encoding](../../encoding/) associato al nome specificato, o nullptr se la codifica non è supportata da questo provider.
## Osservazioni



Sovrascrive il metodo della classe base per fornire la risoluzione della codifica specifica per pagina di codice.

## Vedi anche

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Restituisce la codifica associata all'identificatore di pagina di codice specificato.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| codepage | int | L'identificatore della pagina di codice della codifica da recuperare. |

### ReturnValue

Un puntatore condiviso all'oggetto [Encoding](../../encoding/) associato alla pagina di codice specificata, o nullptr se la codifica non è supportata da questo provider.
## Osservazioni



Sovrascrive il metodo della classe base per fornire la risoluzione della codifica specifica per pagina di codice.

## Vedi anche

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
