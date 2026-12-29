---
title: "System::Web::Services::Protocols::SoapHttpClientProtocol class"
linktitle: "SoapHttpClientProtocol"
second_title: "Aspose.Font C++ için"
description: "System::Web::Services::Protocols::SoapHttpClientProtocol sınıfı. SOAP kullanıldığında istemci vekil hizmetleri bu sınıftan miras almalıdır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirin."
type: docs
weight: 900
url: /tr/cpp/system.web.services.protocols/soaphttpclientprotocol/
---
## SoapHttpClientProtocol class


SOAP kullanıldığında istemci vekil hizmetleri bu sınıftan miras almalıdır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi işlevlere argüman olarak geçirin.

```cpp
class SoapHttpClientProtocol : public System::Web::Services::Protocols::HttpWebClientProtocol
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Discover](./discover/)() | Geçerli örneği XML [Web](../../system.web/) hizmetine bağlar. |
| [get_SoapVersion](./get_soapversion/)() | SOAP sürümünü alır. |
| [InitializeSerializers](./initializeserializers/)(const System::TypeInfo\&, System::SharedPtr\<System::Xml::Serialization::XmlSerializerImplementation\>, String) | Dahili alanları başlatır. |
| [set_SoapVersion](./set_soapversion/)(SoapProtocolVersion) | SOAP sürümünü ayarlar. |
| [SoapHttpClientProtocol](./soaphttpclientprotocol/)() | Yeni bir örnek oluşturur. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [uri](../webclientprotocol/uri/) | XML [Web](../../system.web/) hizmeti URI'si. |
## Ayrıca Bakınız

* Class [HttpWebClientProtocol](../httpwebclientprotocol/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
