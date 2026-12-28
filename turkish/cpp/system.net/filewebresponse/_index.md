---
title: "System::Net::FileWebResponse sınıfı"
linktitle: "FileWebResponse"
second_title: "Aspose.Font C++ için"
description: "System::Net::FileWebResponse sınıfı. Dosya sistemiyle çalışmak için WebResponse soyut sınıfının bir uygulamasını sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate (ayrılmalıdır). Bu tür bir örneği yığına (stack) veya operator new kullanarak oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 1200
url: /tr/cpp/system.net/filewebresponse/
---
## FileWebResponse class


Dosya sistemiyle çalışmak için [WebResponse](../webresponse/) soyut sınıfının bir uygulamasını sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tür bir örneği yığına (stack) veya operator new kullanarak oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class FileWebResponse : public System::Net::WebResponse
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Close](./close/)() override | Yanıt akışını kapatır. |
| [FileWebResponse](./filewebresponse/)(System::SharedPtr\<Uri\>) | Yeni bir örnek oluşturur. |
| [get_ContentLength](./get_contentlength/)() override | RTTI bilgisi. |
| [get_ContentType](./get_contenttype/)() override | Kaynağın MIME tipini döndürür. |
| [get_Headers](./get_headers/)() override | Mevcut yanıt ile ilişkili başlıkların koleksiyonunu döndürür. |
| [get_ResponseUri](./get_responseuri/)() override | Kaynağın URI'sini döndürür. |
| [get_SupportsHeaders](./get_supportsheaders/)() override | Geçerli yanıtın üstbilgileri destekleyip desteklemediğini gösteren bir değer döndürür. |
| [GetResponseStream](./getresponsestream/)() override | Yanıt akışını döndürür. |
## Ayrıca Bakınız

* Class [WebResponse](../webresponse/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
