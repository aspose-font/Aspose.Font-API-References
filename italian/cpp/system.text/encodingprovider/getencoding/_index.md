---
title: "System::Text::EncodingProvider::GetEncoding metodo"
linktitle: "GetEncoding"
second_title: "Aspose.Font per C++"
description: "System::Text::EncodingProvider::GetEncoding metodo. Ottiene la codifica associata al nome specificato in C++."
type: docs
weight: 100
url: /it/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Restituisce la codifica associata al nome specificato.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | const String\\& | Il nome della codifica da recuperare. |

### ReturnValue

Un puntatore condiviso all'oggetto [Encoding](../../encoding/) associato al nome specificato, o nullptr se la codifica non è supportata da questo provider.
## Osservazioni



Questo metodo è destinato ad essere sovrascritto in una classe derivata.

## Vedi anche

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Restituisce la codifica associata all'identificatore di pagina di codice specificato.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| codepage | int | L'identificatore della pagina di codice della codifica da recuperare. |

### ReturnValue

Un puntatore condiviso all'oggetto [Encoding](../../encoding/) associato alla pagina di codice specificata, o nullptr se la codifica non è supportata da questo provider.
## Osservazioni



Questo metodo è destinato ad essere sovrascritto in una classe derivata.

## Vedi anche

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
