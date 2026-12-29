---
title: "System::Net::WebExceptionStatus enum"
linktitle: "WebExceptionStatus"
second_title: "Aspose.Font för C++"
description: "System::Net::WebExceptionStatus enum. Enumererar statuskoderna för WebException‑klassen i C++."
type: docs
weight: 5000
url: /sv/cpp/system.net/webexceptionstatus/
---
## WebExceptionStatus enum


Enumererar statuskoderna för klassen [WebException](../webexception/).

```cpp
enum class WebExceptionStatus
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Success | 0 | Inga fel inträffade. |
| NameResolutionFailure | 1 | Namnlösningstjänsten kunde inte lösa värdnamnet. |
| ConnectFailure | 2 | Den fjärranslutna tjänstepunkten kunde inte kontaktas på transportnivå. |
| ReceiveFailure | 3 | Ett komplett svar mottas inte från den fjärranslutna servern. |
| SendFailure | 4 | En komplett begäran kunde inte skickas till den fjärranslutna servern. |
| PipelineFailure | 5 | Begäran var en pipeline-begäran och anslutningen stängdes innan svaret mottogs. |
| RequestCanceled | 6 | Begäran avbröts eller ett oklassificerbart fel inträffade. |
| ProtocolError | 7 | Svaret som mottogs från servern var komplett men indikerade ett fel på protokollnivå. |
| ConnectionClosed | 8 | Anslutningen stängdes för tidigt. |
| TrustFailure | 9 | Ett servercertifikat kunde inte valideras. |
| SecureChannelFailure | 10 | Ett fel inträffade när en anslutning upprättades med SSL. |
| ServerProtocolViolation | 11 | Serverns svar var inte ett giltigt HTTP-svar. |
| KeepAliveFailure | 12 | Anslutningen för en begäran som specificerar 'Keep-Alive'-headern stängdes oväntat. |
| Pågående | 13 | En intern asynkron begäran är pågående. |
| Tidsgräns | 14 | Inget svar mottogs under tidsgränsen för en begäran. |
| ProxyNameResolutionFailure | 15 | Namnlösningstjänsten kunde inte lösa proxyvärdens namn. |
| UnknownError | 16 | Ett undantag av okänd typ har inträffat. |
| MessageLengthLimitExceeded | 17 | Ett meddelande som överskred den angivna gränsen mottogs. |
| CacheEntryNotFound | 18 | Den angivna cacheposten hittades inte. |
| RequestProhibitedByCachePolicy | 19 | Begäran tilläts inte av cachepolicyn. |
| RequestProhibitedByProxy | 20 | Denna begäran tilläts inte av proxyn. |

## Se även

* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
