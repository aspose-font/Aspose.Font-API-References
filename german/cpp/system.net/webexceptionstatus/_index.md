---
title: "System::Net::WebExceptionStatus enum"
linktitle: "WebExceptionStatus"
second_title: "Aspose.Font für C++"
description: "System::Net::WebExceptionStatus enum. Enumeriert die Statuscodes der WebException-Klasse in C++."
type: docs
weight: 5000
url: /de/cpp/system.net/webexceptionstatus/
---
## WebExceptionStatus enum


Enumeriert die Statuscodes der [WebException](../webexception/) Klasse.

```cpp
enum class WebExceptionStatus
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Success | 0 | Keine Fehler aufgetreten. |
| NameResolutionFailure | 1 | Der Namensauflösungsdienst konnte den Hostnamen nicht auflösen. |
| ConnectFailure | 2 | Der entfernte Dienstpunkt konnte auf der Transporteebene nicht kontaktiert werden. |
| ReceiveFailure | 3 | Eine vollständige Antwort wurde vom entfernten Server nicht empfangen. |
| SendFailure | 4 | Eine vollständige Anfrage konnte nicht an den entfernten Server gesendet werden. |
| PipelineFailure | 5 | Die Anfrage war eine pipelined-Anfrage und die Verbindung wurde geschlossen, bevor die Antwort empfangen wurde. |
| RequestCanceled | 6 | Die Anfrage wurde abgebrochen oder ein nicht klassifizierbarer Fehler ist aufgetreten. |
| ProtocolError | 7 | Die vom Server erhaltene Antwort war vollständig, zeigte jedoch einen protokollbezogenen Fehler an. |
| ConnectionClosed | 8 | Die Verbindung wurde vorzeitig geschlossen. |
| TrustFailure | 9 | Ein Serverzertifikat konnte nicht validiert werden. |
| SecureChannelFailure | 10 | Beim Herstellen einer Verbindung über SSL ist ein Fehler aufgetreten. |
| ServerProtocolViolation | 11 | Die Serverantwort war keine gültige HTTP-Antwort. |
| KeepAliveFailure | 12 | Die Verbindung für eine Anfrage, die den 'Keep-Alive'-Header angibt, wurde unerwartet geschlossen. |
| Pending | 13 | Eine interne asynchrone Anfrage steht aus. |
| Timeout | 14 | Während des Zeitüberschreitungszeitraums für eine Anfrage wurde keine Antwort empfangen. |
| ProxyNameResolutionFailure | 15 | Der Namensauflösungsdienst konnte den Proxy-Hostnamen nicht auflösen. |
| UnknownError | 16 | Eine Ausnahme unbekannten Typs ist aufgetreten. |
| MessageLengthLimitExceeded | 17 | Eine Nachricht, die das festgelegte Limit überschritt, wurde empfangen. |
| CacheEntryNotFound | 18 | Der angegebene Cache-Eintrag wurde nicht gefunden. |
| RequestProhibitedByCachePolicy | 19 | Die Anfrage wurde durch die Cache-Richtlinie nicht erlaubt. |
| RequestProhibitedByProxy | 20 | Diese Anfrage wurde vom Proxy nicht erlaubt. |

## Siehe auch

* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
