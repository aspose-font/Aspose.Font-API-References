---
title: "System::Web::Services::Protocols::WebClientProtocol class"
linktitle: "WebClientProtocol"
second_title: "Aspose.Font für C++"
description: "System::Web::Services::Protocols::WebClientProtocol Klasse. Diese Basisklasse wird in allen XML-Webservice-Client‑Proxys verwendet, die mit ASP.NET erstellt wurden. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs im Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 1100
url: /de/cpp/system.web.services.protocols/webclientprotocol/
---
## WebClientProtocol class


Diese Basisklasse wird in allen XML [Web](../../system.web/) Service‑Client‑Proxys verwendet, die mit ASP.NET erstellt wurden. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs im Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion‑Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class WebClientProtocol : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [Abort](./abort/)() | Bricht die Anforderung ab. |
| [get_ConnectionGroupName](./get_connectiongroupname/)() | Gibt den Namen der Verbindungsgruppe zurück. |
| [get_Credentials](./get_credentials/)() | Liefert die Authentifizierungsinformationen. |
| [get_PreAuthenticate](./get_preauthenticate/)() | Ermittelt einen Wert, der angibt, ob die Vorabauthentifizierung aktiviert ist. |
| [get_RequestEncoding](./get_requestencoding/)() | Ermittelt die Codierung, die für die Client‑Anfragen verwendet wird. |
| [get_Timeout](./get_timeout/)() | Liefert den Zeitraum, der abgewartet wird, bevor die Anfrage abläuft. |
| [get_Uri](./get_uri/)() | Ermittelt die XML [Web](../../system.web/) Service‑URI. |
| [get_Url](./get_url/)() | Ermittelt die XML [Web](../../system.web/) Service‑URL. |
| [get_UseDefaultCredentials](./get_usedefaultcredentials/)() | Gibt einen Wert zurück, der angibt, ob die Eigenschaft 'Credential' gleich der Eigenschaft 'DefaultCredentials' ist. |
| [set_ConnectionGroupName](./set_connectiongroupname/)(String) | Legt den Namen der Verbindungsgruppe fest. |
| [set_Credentials](./set_credentials/)(System::SharedPtr\<Net::ICredentials\>) | Setzt die Authentifizierungsinformationen. |
| [set_PreAuthenticate](./set_preauthenticate/)(bool) | Setzt einen Wert, der angibt, ob die Vorabauthentifizierung aktiviert ist. |
| [set_RequestEncoding](./set_requestencoding/)(System::SharedPtr\<Text::Encoding\>) | Setzt die Codierung, die für die Client‑Anfragen verwendet wird. |
| [set_Timeout](./set_timeout/)(int32_t) | Setzt den Zeitraum, der abgewartet wird, bevor die Anfrage abläuft. |
| [set_Uri](./set_uri/)(System::SharedPtr\<Uri\>) | Setzt die XML [Web](../../system.web/) Service‑URI. |
| [set_Url](./set_url/)(String) | Setzt die XML [Web](../../system.web/) Service‑URL. |
| [set_UseDefaultCredentials](./set_usedefaultcredentials/)(bool) | Legt einen Wert fest, der angibt, ob die Eigenschaft 'Credential' gleich der Eigenschaft 'DefaultCredentials' ist. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| [uri](./uri/) | Die XML‑[Web](../../system.web/)-Dienst‑URI. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
