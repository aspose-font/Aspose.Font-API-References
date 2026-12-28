---
title: "System::UriBuilder sınıfı"
linktitle: "UriBuilder"
second_title: "Aspose.Font C++ için"
description: "System::UriBuilder sınıfı. Evrensel kaynak tanımlayıcılarını (URI'leri) oluşturmak ve değiştirmek için yöntemler sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate edilmelidir. Bu tür bir örnek asla yığına (stack) ya da new operatörüyle oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 7700
url: /tr/cpp/system/uribuilder/
---
## UriBuilder class


URI'leri (evrensel kaynak tanımlayıcıları) oluşturmak ve değiştirmek için yöntemler sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tür bir örnek asla yığına (stack) ya da new operatörüyle oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class UriBuilder : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Scheme](./get_scheme/)() const | Geçerli nesne tarafından oluşturulan URI'nin şemasını döndürür. |
| [get_Uri](./get_uri/)() const | Geçerli nesne tarafından oluşturulan [Uri](../uri/) nesnesini döndürür. |
| [set_Port](./set_port/)(int) | URI'nin port numarasını ayarlar. |
| [set_Scheme](./set_scheme/)(const String\&) | Geçerli nesne tarafından oluşturulan URI'nin şemasını belirtilen değere ayarlar. |
| [ToString](./tostring/)() const override | Geçerli nesne tarafından oluşturulan URI'nin dize temsili döndürülür. |
| [UriBuilder](./uribuilder/)(const String\&) | [UriBuilder](./) nesnesi oluşturur; bu nesne belirtilen URI'yi temsil eder. |
| [UriBuilder](./uribuilder/)(const SharedPtr\<Uri\>\&) | [UriBuilder](./) nesnesi oluşturur; bu nesne belirtilen URI'yi temsil eder. |
## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
