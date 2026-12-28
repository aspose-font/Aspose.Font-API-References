---
title: "System::Net::Http::Headers::HttpRequestHeaders sınıfı"
linktitle: "HttpRequestHeaders"
second_title: "Aspose.Font C++ için"
description: "System::Net::Http::Headers::HttpRequestHeaders sınıfı. ''Request'' başlıklarının koleksiyonunu temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığına (stack) veya operator new ile oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'da fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 1000
url: /tr/cpp/system.net.http.headers/httprequestheaders/
---
## HttpRequestHeaders class


'Request' başlıklarının koleksiyonunu temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığına (stack) veya operator new ile oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class HttpRequestHeaders : public System::Net::Http::Headers::HttpHeaders
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AddHeaders](./addheaders/)(System::SharedPtr\<HttpHeaders\>) override | Belirtilen HttpHeaders sınıfı örneğini mevcut olanla birleştirir. |
| static [AddKnownHeaders](./addknownheaders/)(System::SharedPtr\<Collections::Generic::HashSet\<String\>\>) | Bilinen başlıkları belirtilen koleksiyona ekler. |
| [get_Accept](./get_accept/)() | RTTI bilgisi. |
| [get_AcceptCharset](./get_acceptcharset/)() | 'Accept-Charset' başlığının değerini döndürür. |
| [get_AcceptEncoding](./get_acceptencoding/)() | 'Accept-Encoding' başlığının değerini döndürür. |
| [get_AcceptLanguage](./get_acceptlanguage/)() | 'Accept-Language' başlığının değerini döndürür. |
| [get_Authorization](./get_authorization/)() | 'Authorization' başlığının değerini alır. |
| [get_CacheControl](./get_cachecontrol/)() | 'Cache-Control' başlığının değerini alır. |
| [get_Connection](./get_connection/)() | 'Connection' başlığının değerini döndürür. |
| [get_ConnectionClose](./get_connectionclose/)() | 'Connection' başlık değerinin 'Close' içerip içermediğini gösteren bir değer alır. |
| [get_Date](./get_date/)() | 'Date' başlığının değerini alır. |
| [get_Expect](./get_expect/)() | 'Expect' başlığının değerini döndürür. |
| [get_ExpectContinue](./get_expectcontinue/)() | 'Expect' başlık değerinin 'Continue' içerip içermediğini gösteren bir değer alır. |
| [get_From](./get_from/)() | 'From' başlığının değerini alır. |
| [get_Host](./get_host/)() | 'Host' başlığının değerini alır. |
| [get_IfMatch](./get_ifmatch/)() | 'If-Match' başlığının değerini döndürür. |
| [get_IfModifiedSince](./get_ifmodifiedsince/)() | Alır 'If-Modified-Since' başlığının değerini. |
| [get_IfNoneMatch](./get_ifnonematch/)() | Döndürür 'If-None-Match' başlığının değerini. |
| [get_IfRange](./get_ifrange/)() | Alır 'If-Range' başlığının değerini. |
| [get_IfUnmodifiedSince](./get_ifunmodifiedsince/)() | Alır 'If-Unmodified-Since' başlığının değerini. |
| [get_MaxForwards](./get_maxforwards/)() | Alır 'Max-Forwards' başlığının değerini. |
| [get_Pragma](./get_pragma/)() | Döndürür 'Pragma' başlığının değerini. |
| [get_ProxyAuthorization](./get_proxyauthorization/)() | Alır 'Proxy-Authorization' başlığının değerini. |
| [get_Range](./get_range/)() | Alır '[Range](../../system/range/)' başlığının değerini. |
| [get_Referrer](./get_referrer/)() | 'Referer' başlığının değerini alır. |
| [get_TE](./get_te/)() | Döndürür 'TE' başlığının değerini. |
| [get_Trailer](./get_trailer/)() | Döndürür 'Trailer' başlığının değerini. |
| [get_TransferEncoding](./get_transferencoding/)() | Döndürür 'Transfer-Encoding' başlığının değerini. |
| [get_TransferEncodingChunked](./get_transferencodingchunked/)() | Alır 'Transfer-Encoding' başlığı değerinin 'Chunked' içerip içermediğini gösteren bir değeri. |
| [get_Upgrade](./get_upgrade/)() | Döndürür 'Upgrade' başlığının değerini. |
| [get_UserAgent](./get_useragent/)() | Döndürür 'User-Agent' başlığının değerini. |
| [get_Via](./get_via/)() | Döndürür 'Via' başlığının değerini. |
| [get_Warning](./get_warning/)() | Döndürür 'Warning' başlığının değerini. |
| [HttpRequestHeaders](./httprequestheaders/)() | Yeni bir örnek oluşturur. |
| [set_Authorization](./set_authorization/)(System::SharedPtr\<AuthenticationHeaderValue\>) | Ayarlar 'Authorization' başlığının değerini. |
| [set_CacheControl](./set_cachecontrol/)(System::SharedPtr\<CacheControlHeaderValue\>) | Ayarlar 'Cache-Control' başlığının değerini. |
| [set_ConnectionClose](./set_connectionclose/)(Nullable\<bool\>) | Ayarlar 'Connection' başlığı değerinin 'Close' içerip içermediğini gösteren bir değeri. |
| [set_Date](./set_date/)(Nullable\<DateTimeOffset\>) | Ayarlar 'Date' başlığının değerini. |
| [set_ExpectContinue](./set_expectcontinue/)(Nullable\<bool\>) | Ayarlar 'Expect' başlığı değerinin 'Continue' içerip içermediğini gösteren bir değeri. |
| [set_From](./set_from/)(String) | Ayarlar 'From' başlığının değerini. |
| [set_Host](./set_host/)(String) | Ayarlar 'Host' başlığının değerini. |
| [set_IfModifiedSince](./set_ifmodifiedsince/)(Nullable\<DateTimeOffset\>) | Ayarlar 'If-Modified-Since' başlığının değerini. |
| [set_IfRange](./set_ifrange/)(System::SharedPtr\<RangeConditionHeaderValue\>) | Ayarlar 'If-Range' başlığının değerini. |
| [set_IfUnmodifiedSince](./set_ifunmodifiedsince/)(Nullable\<DateTimeOffset\>) | 'If-Unmodified-Since' başlığının bir değerini ayarlar. |
| [set_MaxForwards](./set_maxforwards/)(Nullable\<int32_t\>) | 'Max-Forwards' başlığının bir değerini ayarlar. |
| [set_ProxyAuthorization](./set_proxyauthorization/)(System::SharedPtr\<AuthenticationHeaderValue\>) | 'Proxy-Authorization' başlığının bir değerini ayarlar. |
| [set_Range](./set_range/)(System::SharedPtr\<RangeHeaderValue\>) | '[Range](../../system/range/)' başlığının bir değerini ayarlar. |
| [set_Referrer](./set_referrer/)(System::SharedPtr\<Uri\>) | 'Referer' başlığının değerini ayarlar. |
| [set_TransferEncodingChunked](./set_transferencodingchunked/)(Nullable\<bool\>) | 'Transfer-Encoding' başlık değerinin 'Chunked' içerip içermediğini gösteren bir değeri ayarlar. |
## Ayrıca Bakınız

* Class [HttpHeaders](../httpheaders/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
