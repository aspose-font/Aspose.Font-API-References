---
title: "System::Net::WebResponse class"
linktitle: "WebResponse"
second_title: "Aspose.Font C++ için"
description: "System::Net::WebResponse sınıfı. Bir web yanıtını temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığıt (stack) üzerinde veya new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 4100
url: /tr/cpp/system.net/webresponse/
---
## WebResponse class


Bir web yanıtını temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığıt üzerinde veya new operatörüyle oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class WebResponse : public System::IDisposable
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Close](./close/)() | Yanıt akışını kapatır. |
| [Dispose](./dispose/)() override | Hiçbir şey yapmaz. |
| virtual [get_ContentLength](./get_contentlength/)() | RTTI bilgisi. |
| virtual [get_ContentType](./get_contenttype/)() | Kaynağın MIME tipini döndürür. |
| virtual [get_Headers](./get_headers/)() | Mevcut yanıt ile ilişkili başlıkların koleksiyonunu döndürür. |
| virtual [get_ResponseUri](./get_responseuri/)() | Kaynağın URI'sini döndürür. |
| virtual [get_SupportsHeaders](./get_supportsheaders/)() | Geçerli yanıtın üstbilgileri destekleyip desteklemediğini gösteren bir değer döndürür. |
| virtual [GetResponseStream](./getresponsestream/)() | Yanıt akışını döndürür. |
## Ayrıca Bakınız

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
