---
title: "System::Text::UnicodeEncoding sınıfı"
linktitle: "UnicodeEncoding"
second_title: "Aspose.Font C++ için"
description: "System::Text::UnicodeEncoding sınıfı. Unicode kodlaması. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Yığını üzerinde veya operator new kullanarak bu tipin örneğini oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 2700
url: /tr/cpp/system.text/unicodeencoding/
---
## UnicodeEncoding class


[Unicode](../../system.text.unicode/) encoding. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class UnicodeEncoding : public System::Text::ICUEncoding
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Clone](./clone/)() override | Kodlama nesnesini klonlar. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | Kodlamaları karşılaştırır. |
| [GetHashCode](./gethashcode/)() const override | Kodlamayı hash'ler. |
| [GetMaxByteCount](./getmaxbytecount/)(int) override | Belirtilen sayıda karakteri kodlamak için gereken azami bayt sayısını al. |
| [GetMaxCharCount](./getmaxcharcount/)(int) override | Belirtilen sayıda baytı çözümlemek için gereken azami karakter sayısını al. |
| [GetPreamble](./getpreamble/)() override | Kodlamayı belirten bir bayt dizisini döndürür (örn. BOM). |
| [operator==](./operator==/)(const UnicodeEncoding\&) const | Kodlamaları kod sayfalarına ve bayraklara göre karşılaştırır. |
| [UnicodeEncoding](./unicodeencoding/)() | Yapıcı. |
| [UnicodeEncoding](./unicodeencoding/)(bool, bool) | Yapıcı. |
| [UnicodeEncoding](./unicodeencoding/)(bool, bool, bool) | Yapıcı. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static constexpr [BIG_UNICODE_CODE_PAGE](./big_unicode_code_page/) | Big endian kod sayfası numarası. |
| static constexpr [DEFAULT_CODE_PAGE](../encoding/default_code_page/) | Varsayılan kod sayfası değeri. |
| static constexpr [UNICODE_CODE_PAGE](./unicode_code_page/) | Little endian kod sayfası numarası. |
## Ayrıca Bakınız

* Class [ICUEncoding](../icuencoding/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
