---
title: "System::Text::DecoderFallbackBuffer sınıfı"
linktitle: "DecoderFallbackBuffer"
second_title: "Aspose.Font C++ için"
description: "System::Text::DecoderFallbackBuffer sınıfı. Geri dönüşüm uygulaması için tampon sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Yığın üzerinde veya operator new kullanarak bu tipin örneğini oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 700
url: /tr/cpp/system.text/decoderfallbackbuffer/
---
## DecoderFallbackBuffer class


Geri dönüş (fallback) uygulaması için bir tampon sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin bir örneğini yığına (stack) veya operator new ile oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class DecoderFallbackBuffer : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Fallback](./fallback/)(ArrayPtr\<uint8_t\>, int) | Gerçek geri dönüş prosedürünü uygular. |
| virtual [get_Remaining](./get_remaining/)() const | İşlenecek kalan karakter sayısını alır. |
| virtual [GetNextChar](./getnextchar/)() | Geri dönüş tamponundaki bir sonraki karakteri çıkarır. |
| virtual [MovePrevious](./moveprevious/)() | Mümkünse tampon konumunu bir adım geri hareket ettirir. |
| virtual [Reset](./reset/)() | Tamponu başlangıç durumuna sıfırlar. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
