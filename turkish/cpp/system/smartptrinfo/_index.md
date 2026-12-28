---
title: "System::SmartPtrInfo sınıfı"
linktitle: "SmartPtrInfo"
second_title: "Aspose.Font C++ için"
description: "System::SmartPtrInfo sınıfı. Final tipi bilmeden SmartPtr''s içeriğini test etmek ve değiştirmek için hizmet sınıfı. Çöp toplama ve döngü referanslarının tespiti vb. için kullanılır. Bunu ''pointer to pointer'' gibi düşünün. SmartPtr''s temel tipini kullanamıyoruz çünkü yok; bunun yerine C++'ta bu ''info'' sınıfını kullanıyoruz."
type: docs
weight: 6500
url: /tr/cpp/system/smartptrinfo/
---
## SmartPtrInfo class


Final tipi bilmeden [SmartPtr](../smartptr/)'s içeriğini test etmek ve değiştirmek için hizmet sınıfı. Çöp toplama ve döngü referanslarının tespiti vb. için kullanılır. Bunu 'pointer to pointer' gibi düşünün. [SmartPtr](../smartptr/)'s temel tipini kullanamıyoruz çünkü yok; bunun yerine bu 'info' sınıfını kullanıyoruz.

```cpp
class SmartPtrInfo
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [getInternalPtr](./getinternalptr/)() const | İşaret edilen ham nesnenin işaret ettiği nesneyi alır. |
| [getObject](./getobject/)() const | İşaret edilen nesnenin işaret ettiği nesneyi alır. |
| [getOwned](./getowned/)() const | Nesnenin sahip olduğu işaretçiyi alır. |
| [operator bool](./operatorbool/)() const | Info nesnesinin null olmayan bir işaretçiye işaret edip etmediğini kontrol eder. |
| [operator!](./operator!/)() const | Info nesnesinin null olmayan bir işaretçiye işaret etmediğini kontrol eder. |
| [operator->](./operator-_/)() const | İşaret edilen işaretçi tarafından işaret edilen [Object](../object/) metodlarını çağırmaya izin verir. |
| [operator<](./operator_/)(const SmartPtrInfo\&) const | İki info nesnesi tarafından referans verilen işaretçilerin değerlerini less karşılaştırır. |
| [SmartPtrInfo](./smartptrinfo/)() | Boş bir [SmartPtrInfo](./) nesnesi oluşturur. |
| explicit [SmartPtrInfo](./smartptrinfo/)(const SmartPtr\<T\>\&) | Belirli bir akıllı gösterici hakkında bilgi içeren bir [SmartPtrInfo](./) nesnesi oluşturur. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
