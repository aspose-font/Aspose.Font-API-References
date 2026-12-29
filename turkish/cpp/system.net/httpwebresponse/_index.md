---
title: "System::Net::HttpWebResponse sınıfı"
linktitle: "HttpWebResponse"
second_title: "Aspose.Font C++ için"
description: "System::Net::HttpWebResponse sınıfı. HTTP web yanıtını temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate edilmelidir. Bu tür bir örnek hiçbir zaman yığıt üzerinde veya new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 2200
url: /tr/cpp/system.net/httpwebresponse/
---
## HttpWebResponse class


HTTP web yanıtını temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tür bir örnek hiçbir zaman yığıt üzerinde veya new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class HttpWebResponse : public System::Net::WebResponse
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Close](./close/)() override | Yanıt akışını kapatır. |
| [get_CharacterSet](./get_characterset/)() | Henüz uygulanmadı. |
| [get_ContentLength](./get_contentlength/)() override | RTTI bilgisi. |
| [get_ContentType](./get_contenttype/)() override | Kaynağın MIME tipini döndürür. |
| virtual [get_Cookies](./get_cookies/)() | Web yanıtı ile ilişkili çerezleri döndürür. |
| [get_Headers](./get_headers/)() override | Mevcut yanıt ile ilişkili başlıkların koleksiyonunu döndürür. |
| virtual [get_Method](./get_method/)() | HTTP metodunu döndürür. |
| [get_ResponseUri](./get_responseuri/)() override | Kaynağın URI'sini döndürür. |
| virtual [get_StatusCode](./get_statuscode/)() | Web yanıtı ile ilişkili HTTP durum kodunu döndürür. |
| virtual [get_StatusDescription](./get_statusdescription/)() | Durum kodunun dize temsilini döndürür. |
| [get_SupportsHeaders](./get_supportsheaders/)() override | Geçerli yanıtın üstbilgileri destekleyip desteklemediğini gösteren bir değer döndürür. |
| [GetResponseHeader](./getresponseheader/)(String) | Belirtilen üstbilgi adı için karşılık gelen değeri döndürür. |
| [GetResponseStream](./getresponsestream/)() override | Yanıt akışını döndürür. |
| [HttpWebResponse](./httpwebresponse/)(System::SharedPtr\<Http::HttpResponseMessage\>, System::SharedPtr\<Uri\>, System::SharedPtr\<CookieContainer\>) | Yeni bir örnek oluşturur. |
## Ayrıca Bakınız

* Class [WebResponse](../webresponse/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
