---
title: "System::Net::HttpWebRequest Klasse"
linktitle: "HttpWebRequest"
second_title: "Aspose.Font für C++"
description: "System::Net::HttpWebRequest Klasse. Stellt die HTTP-Webanforderung dar. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 2100
url: /de/cpp/system.net/httpwebrequest/
---
## HttpWebRequest class


Stellt die HTTP-Webanforderung dar. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class HttpWebRequest : public System::Net::WebRequest
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Abort](./abort/)() override | Bricht die aktuelle Anforderung ab. |
| virtual [AddRange](./addrange/)(int32_t) | Fügt den Header '[Range](../../system/range/)' zur aktuellen Anforderung hinzu. |
| virtual [AddRange](./addrange/)(System::String, int32_t, int32_t) | Fügt den Header '[Range](../../system/range/)' zur aktuellen Anforderung hinzu. |
| [BeginGetRequestStream](./begingetrequeststream/)(AsyncCallback, System::SharedPtr\<Object\>) override | Startet eine asynchrone Operation, um einen Stream zum Schreiben von Daten in die Ressource zu erhalten. |
| [BeginGetResponse](./begingetresponse/)(AsyncCallback, System::SharedPtr\<Object\>) override | Startet eine asynchrone Anforderung für die Ressource. |
| [EndGetRequestStream](./endgetrequeststream/)(System::SharedPtr\<IAsyncResult\>) override | Wartet, bis die angegebene asynchrone Operation zum Abrufen eines Streams abgeschlossen ist. |
| [EndGetResponse](./endgetresponse/)(System::SharedPtr\<IAsyncResult\>) override | Wartet, bis die angegebene asynchrone Anforderung für die Ressource abgeschlossen ist. |
| [get_Accept](./get_accept/)() | Gibt den Wert des HTTP-Headers 'Accept' zurück. |
| virtual [get_AllowAutoRedirect](./get_allowautoredirect/)() | Gibt einen Wert zurück, der angibt, ob die Anforderung Weiterleitungen folgen soll. |
| virtual [get_AllowReadStreamBuffering](./get_allowreadstreambuffering/)() | Gibt einen Wert zurück, der angibt, ob die von der Ressource empfangenen Daten gepuffert werden müssen. |
| virtual [get_AllowWriteStreamBuffering](./get_allowwritestreambuffering/)() | Gibt einen Wert zurück, der angibt, ob das Pufferen für das Senden von Daten aktiviert ist. |
| virtual [get_ClientCertificates](./get_clientcertificates/)() | Gibt die Sammlung der Zertifikate zurück, die mit der aktuellen Anforderung verknüpft sind. |
| [get_ConnectionGroupName](./get_connectiongroupname/)() override | Gibt den Namen der Verbindungsgruppe zurück. |
| [get_ContentLength](./get_contentlength/)() override | Gibt die Anzahl der Bytes der Anforderungsdaten zurück, die gesendet werden sollen. |
| [get_ContentType](./get_contenttype/)() override | Gibt den MIME-Typ der Anforderung zurück. |
| [get_ContinueTimeout](./get_continuetimeout/)() | Gibt einen Timeout zurück, um zu warten, bis der Statuscode 100-Continue empfangen wird. |
| virtual [get_CookieContainer](./get_cookiecontainer/)() | Gibt einen Cookie-Container zurück, der mit der aktuellen Webanforderung verknüpft ist. |
| [get_Credentials](./get_credentials/)() override | Gibt Authentifizierungsinformationen zurück, die mit der aktuellen Anforderung verknüpft sind. |
| virtual [get_HaveResponse](./get_haveresponse/)() | Gibt einen Wert zurück, der angibt, ob eine Antwort empfangen wurde. |
| [get_Headers](./get_headers/)() override | Gibt die Sammlung der HTTP-Header zurück. |
| virtual [get_KeepAlive](./get_keepalive/)() | Gibt einen Wert zurück, der angibt, ob die aktuelle Anforderung den 'Keep-Alive'-Header enthalten muss. |
| virtual [get_MaximumAutomaticRedirections](./get_maximumautomaticredirections/)() | Gibt die maximale Anzahl zulässiger Weiterleitungen zurück. |
| [get_Method](./get_method/)() override | Gibt die HTTP-Methode zurück. |
| [get_PreAuthenticate](./get_preauthenticate/)() override | Gibt einen Wert zurück, der angibt, ob die Anforderung vorab authentifiziert werden muss. |
| [get_Proxy](./get_proxy/)() override | Gibt den HTTP-Proxy zurück. |
| virtual [get_Referer](./get_referer/)() | Gibt einen Wert des 'Referer'-Headers zurück. |
| [get_RequestUri](./get_requesturi/)() override | Gibt die Anforderungs-URI zurück. |
| virtual [get_SendChunked](./get_sendchunked/)() | Gibt einen Wert zurück, der angibt, ob Daten in Segmenten gesendet werden müssen. |
| [get_ServicePoint](./get_servicepoint/)() | Gibt einen Servicepunkt zurück, der die Netzwerkverbindung zur Ressource darstellt. |
| virtual [get_SupportsCookieContainer](./get_supportscookiecontainer/)() | Gibt einen Wert zurück, der angibt, ob die aktuelle Anforderung einen Cookie-Container verwenden kann. |
| [get_Timeout](./get_timeout/)() override | Liefert eine Zeitdauer in Millisekunden, nach der die Anforderung abläuft. |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/)() override | Gibt einen Wert zurück, der angibt, ob die Eigenschaft 'Credential' gleich der Eigenschaft 'DefaultCredentials' ist. |
| virtual [get_UserAgent](./get_useragent/)() | Gibt einen Wert des 'User-Agent'-Headers zurück. |
| [GetRequestStream](./getrequeststream/)() override | Gibt den Stream zurück, um Daten in die Ressource zu schreiben. |
| [GetResponse](./getresponse/)() override | Gibt die Webantwort zurück, die mit der aktuellen Webanforderung verknüpft ist. |
| [HttpWebRequest](./httpwebrequest/)(System::SharedPtr\<Uri\>) | Konstruiert eine neue Instanz. |
| [set_Accept](./set_accept/)(String) | Legt den Wert des HTTP‑Headers 'Accept' fest. |
| virtual [set_AllowAutoRedirect](./set_allowautoredirect/)(bool) | Legt einen Wert fest, der angibt, ob die Anforderung Weiterleitungen folgen soll. |
| virtual [set_AllowReadStreamBuffering](./set_allowreadstreambuffering/)(bool) | Legt einen Wert fest, der angibt, ob die von der Ressource empfangenen Daten gepuffert werden müssen. |
| virtual [set_AllowWriteStreamBuffering](./set_allowwritestreambuffering/)(bool) | Legt einen Wert fest, der angibt, ob das Pufferen für das Senden von Daten aktiviert ist. |
| virtual [set_ClientCertificates](./set_clientcertificates/)(System::SharedPtr\<System::Security::Cryptography::X509Certificates::X509CertificateCollection\>) | Legt die Sammlung der Zertifikate fest, die mit der aktuellen Anforderung verknüpft sind. |
| [set_ConnectionGroupName](./set_connectiongroupname/)(System::String) override | Legt den Namen der Verbindungsgruppe fest. |
| [set_ContentLength](./set_contentlength/)(int64_t) override | Legt die Anzahl der Bytes der Anforderungsdaten fest, die gesendet werden sollen. |
| [set_ContentType](./set_contenttype/)(String) override | Legt den MIME‑Typ der Anforderung fest. |
| [set_ContinueTimeout](./set_continuetimeout/)(int32_t) | Legt ein Timeout fest, um zu warten, bis der Statuscode 100‑Continue empfangen wird. |
| virtual [set_CookieContainer](./set_cookiecontainer/)(System::SharedPtr\<System::Net::CookieContainer\>) | Legt einen Cookie‑Container fest, der mit der aktuellen Webanforderung verknüpft ist. |
| [set_Credentials](./set_credentials/)(System::SharedPtr\<ICredentials\>) override | Legt Authentifizierungsinformationen fest, die mit der aktuellen Anforderung verknüpft sind. |
| [set_Headers](./set_headers/)(System::SharedPtr\<WebHeaderCollection\>) override | Legt die Sammlung der HTTP‑Header fest. |
| virtual [set_KeepAlive](./set_keepalive/)(bool) | Legt einen Wert fest, der angibt, ob die aktuelle Anforderung den Header 'Keep-Alive' enthalten muss. |
| virtual [set_MaximumAutomaticRedirections](./set_maximumautomaticredirections/)(int) | Legt die maximale Anzahl zulässiger Weiterleitungen fest. |
| [set_Method](./set_method/)(String) override | Legt die HTTP‑Methode fest. |
| [set_PreAuthenticate](./set_preauthenticate/)(bool) override | Legt einen Wert fest, der angibt, ob die Anforderung vorab authentifiziert werden muss. |
| [set_ProtocolVersion](./set_protocolversion/)(System::Version) | RTTI-Informationen. |
| [set_Proxy](./set_proxy/)(System::SharedPtr\<IWebProxy\>) override | Legt den HTTP‑Proxy fest. |
| virtual [set_Referer](./set_referer/)(System::String) | Legt einen Wert des Headers 'Referer' fest. |
| virtual [set_SendChunked](./set_sendchunked/)(bool) | Legt einen Wert fest, der angibt, ob Daten in Segmenten gesendet werden müssen. |
| [set_Timeout](./set_timeout/)(int) override | Legt eine Zeitdauer in Millisekunden fest, nach der die Anforderung abläuft. |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/)(bool) override | Legt einen Wert fest, der angibt, ob die Eigenschaft 'Credential' gleich der Eigenschaft 'DefaultCredentials' ist. |
| virtual [set_UserAgent](./set_useragent/)(System::String) | Legt einen Wert des Headers 'User-Agent' fest. |
## Siehe auch

* Class [WebRequest](../webrequest/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
