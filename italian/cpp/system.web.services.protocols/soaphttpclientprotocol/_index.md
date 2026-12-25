---
title: "System::Web::Services::Protocols::SoapHttpClientProtocol classe"
linktitle: "SoapHttpClientProtocol"
second_title: "Aspose.Font per C++"
description: "System::Web::Services::Protocols::SoapHttpClientProtocol classe. I servizi proxy client devono ereditare questa classe quando si utilizza SOAP. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 900
url: /it/cpp/system.web.services.protocols/soaphttpclientprotocol/
---
## SoapHttpClientProtocol class


I servizi proxy client devono ereditare questa classe quando si utilizza SOAP. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza questo puntatore per passarla alle funzioni come argomento.

```cpp
class SoapHttpClientProtocol : public System::Web::Services::Protocols::HttpWebClientProtocol
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Discover](./discover/)() | Associa l'istanza corrente al servizio XML [Web](../../system.web/). |
| [get_SoapVersion](./get_soapversion/)() | Ottiene la versione SOAP. |
| [InitializeSerializers](./initializeserializers/)(const System::TypeInfo\&, System::SharedPtr\<System::Xml::Serialization::XmlSerializerImplementation\>, String) | Inizializza i campi interni. |
| [set_SoapVersion](./set_soapversion/)(SoapProtocolVersion) | Imposta la versione SOAP. |
| [SoapHttpClientProtocol](./soaphttpclientprotocol/)() | Crea una nuova istanza. |
## Campi

| Campo | Descrizione |
| --- | --- |
| [uri](../webclientprotocol/uri/) | L'URI del servizio XML [Web](../../system.web/). |
## Vedi anche

* Class [HttpWebClientProtocol](../httpwebclientprotocol/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
