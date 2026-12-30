---
title: "System::Net::SocketAddress class"
linktitle: "SocketAddress"
second_title: "Aspose.Font C++ için"
description: "System::Net::SocketAddress sınıfı. EndPoint sınıfı örnekleri hakkında serileştirilmiş bilgileri depolamak için kullanılır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmamalısınız, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 3400
url: /tr/cpp/system.net/socketaddress/
---
## SocketAddress class


Bu sınıf, [EndPoint](../endpoint/) sınıfı örnekleri hakkında serileştirilmiş bilgileri depolamak için kullanılır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmamalısınız, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class SocketAddress : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | Nesneleri C# [Object.Equals](../../system/object/equals/) semantiğiyle karşılaştırır. |
| [get_Family](./get_family/)() | RTTI bilgisi. |
| [get_Size](./get_size/)() | Temel tamponun boyutunu döndürür. |
| [GetHashCode](./gethashcode/)() const override | C# [Object.GetHashCode()](../../system/object/gethashcode/) metodunun analoğu. Özel nesnelerin hashlenmesini sağlar. |
| [idx_get](./idx_get/)(int32_t) | Belirtilen indeksteki temel tampon değerini alır. |
| [idx_set](./idx_set/)(int32_t, uint8_t) | Belirtilen indeksteki temel tampon değerini ayarlar. |
| [SocketAddress](./socketaddress/)(Sockets::AddressFamily) | Yeni bir örnek oluşturur. |
| [SocketAddress](./socketaddress/)(Sockets::AddressFamily, int32_t) | Yeni bir örnek oluşturur. |
| [ToString](./tostring/)() const override | C# [Object.ToString()](../../system/object/tostring/) metodunun analoğu. Özel nesnelerin stringe dönüştürülmesini sağlar. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
