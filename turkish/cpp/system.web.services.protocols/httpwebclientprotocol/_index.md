---
title: "System::Web::Services::Protocols::HttpWebClientProtocol sınıfı"
linktitle: "HttpWebClientProtocol"
second_title: "Aspose.Font C++ için"
description: "System::Web::Services::Protocols::HttpWebClientProtocol sınıfı. Bu temel sınıf, HTTP kullanan tüm XML Web hizmeti istemci vekillerinde kullanılır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirin."
type: docs
weight: 100
url: /tr/cpp/system.web.services.protocols/httpwebclientprotocol/
---
## HttpWebClientProtocol class


Bu temel sınıf, HTTP kullanan tüm XML [Web](../../system.web/) hizmeti istemci vekillerinde kullanılır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi işlevlere argüman olarak geçirin.

```cpp
class HttpWebClientProtocol : public System::Web::Services::Protocols::WebClientProtocol
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [CheckForCookies](./checkforcookies/)(System::SharedPtr\<Net::HttpWebResponse\>) | Belirtilen isteğin çerezlerini dahili çerez konteynerine ekler. |
| [get_AllowAutoRedirect](./get_allowautoredirect/)() | İstemcinin sunucu yönlendirmelerini takip edip etmediğini gösteren bir değeri alır. |
| [get_ClientCertificates](./get_clientcertificates/)() | İstemci sertifikalarının koleksiyonunu döndürür. |
| [get_CookieContainer](./get_cookiecontainer/)() | Çerezleri depolamak için kullanılan bir konteyneri alır. |
| [get_EnableDecompression](./get_enabledecompression/)() | Açma işleminin etkin olup olmadığını gösteren bir değeri alır. |
| [get_Proxy](./get_proxy/)() | Vekil (proxy) bilgilerini alır. |
| [get_UnsafeAuthenticatedConnectionSharing](./get_unsafeauthenticatedconnectionsharing/)() | İstemci NTLM kimlik doğrulaması kullandığında bağlantı paylaşımının etkin olup olmadığını gösteren bir değeri alır. |
| [get_UserAgent](./get_useragent/)() | 'User-Agent' başlığının değerini alır. |
| [set_AllowAutoRedirect](./set_allowautoredirect/)(bool) | İstemcinin sunucu yönlendirmelerini takip edip etmediğini gösteren bir değeri ayarlar. |
| [set_CookieContainer](./set_cookiecontainer/)(System::SharedPtr\<System::Net::CookieContainer\>) | Çerezleri depolamak için kullanılan bir konteyneri ayarlar. |
| [set_EnableDecompression](./set_enabledecompression/)(bool) | Açma işleminin etkin olup olmadığını gösteren bir değeri ayarlar. |
| [set_Proxy](./set_proxy/)(System::SharedPtr\<Net::IWebProxy\>) | Vekil (proxy) bilgilerini ayarlar. |
| [set_UnsafeAuthenticatedConnectionSharing](./set_unsafeauthenticatedconnectionsharing/)(bool) | İstemci NTLM kimlik doğrulaması kullandığında bağlantı paylaşımının etkin olup olmadığını gösteren bir değeri ayarlar. |
| [set_UserAgent](./set_useragent/)(String) | 'User-Agent' başlığının değerini ayarlar. |
| [UnregisterMapping](./unregistermapping/)(System::SharedPtr\<Object\>) |  |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [uri](../webclientprotocol/uri/) | XML [Web](../../system.web/) hizmeti URI'si. |
## Ayrıca Bakınız

* Class [WebClientProtocol](../webclientprotocol/)
* Namespace [System::Web::Services::Protocols](../)
* Library [Aspose.Font for C++](../../)
