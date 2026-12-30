---
title: "System::UriComponents enum"
linktitle: "UriComponents"
second_title: "Aspose.Font per C++"
description: "System::UriComponents enum. Rappresenta i componenti URI in C++."
type: docs
weight: 9900
url: /it/cpp/system/uricomponents/
---
## UriComponents enum


Rappresenta i componenti URI.

```cpp
enum class UriComponents
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Schema | 1 | I dati dello Scheme. |
| UserInfo | 2 | I dati del UserInfo. |
| Host | 4 | I dati dell'Host. |
| Port | 8 | I dati del Port. |
| SchemeAndServer | n/a | I dati di Scheme, Host e Port. |
| Percorso | 16 | I dati del LocalPath. |
| Query | 32 | I dati della Query. |
| PathAndQuery | n/a | I dati di LocalPath e Query. |
| HttpRequestUrl | n/a | I dati di Scheme, Host, Port, Query e LocalPath. |
| Fragment | 64 | I dati del Fragment. |
| AbsoluteUri | n/a | I dati di Scheme, Host, Port, Quer, LocalPath e Fragment. |
| StrongPort | 128 | I dati del Port; se i dati del Port non sono presenti nel [Uri](../uri/) e una porta predefinita è stata assegnata allo Scheme, viene restituita la porta predefinita; se non esiste una porta predefinita, viene restituito -1. |
| HostAndPort | n/a | I dati dell'Host e del Port; se i dati del Port non sono presenti nel [Uri](../uri/) e una porta predefinita è stata assegnata allo Scheme, viene restituita la porta predefinita. Se non esiste una porta predefinita, viene restituito -1. |
| StrongAuthority | n/a | I dati del UserInfo, Host e Port. Se non ci sono dati del Port nel [Uri](../uri/) e una porta predefinita è stata assegnata allo Scheme, viene restituita la porta predefinita. Se non esiste una porta predefinita, viene restituito -1. |
| NormalizedHost | 256 |  |
| KeepDelimiter | 1073741824 | Specifica che il delimitatore deve essere incluso. |
| SerializationInfoString | n/a | Il contesto completo di [Uri](../uri/) necessario per i serializzatori di [Uri](../uri/). Il contesto include lo scope IPv6. |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
