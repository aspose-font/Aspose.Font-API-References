---
title: "System::Collections::Generic::ICollection sınıfı"
linktitle: "ICollection"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::ICollection sınıfı. Öğelerin koleksiyonunun arayüzü. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirmek için kullanın."
type: docs
weight: 2000
url: /tr/cpp/system.collections.generic/icollection/
---
## ICollection class


Öğelerin koleksiyonunun arayüzü. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi işlevlere argüan olarak geçirmek için kullanın.

```cpp
template<typename T>class ICollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Add](./add/)(const T\&) | Koleksiyona öğe ekler. |
| virtual [Clear](./clear/)() | Koleksiyondan tüm elemanları siler. |
| virtual [Contains](./contains/)(const T\&) const | Öğenin koleksiyonda bulunup bulunmadığını denetler. |
| virtual [CopyTo](./copyto/)(System::ArrayPtr\<T\>, int) | Tüm koleksiyon öğelerini mevcut dizi öğelerine kopyalar. |
| virtual [get_Count](./get_count/)() const | Koleksiyondaki eleman sayısını alır. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Koleksiyonun salt okunur olup olmadığını kontrol eder. |
| [get_SyncRoot](./get_syncroot/)() const | Koleksiyonun senkronize edildiği nesneyi alır. |
| [ICollection](./icollection/)() | Varsayılan yapıcı. |
| [ICollection](./icollection/)(const ICollection\&) | Kopya yapıcı. |
| [ICollection](./icollection/)(ICollection\&&) | Taşıma yapıcı. |
| [operator=](./operator=/)(ICollection\&&) | Taşıma atama operatörü. |
| [operator=](./operator=/)(const ICollection\&) | Taşıma atama operatörü. |
| virtual [Remove](./remove/)(const T\&) | Koleksiyondan öğeyi siler. |
| virtual [~ICollection](./~icollection/)() | Yıkıcı. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [ThisType](./thistype/) | Koleksiyon türü adı. |
| [ValueType](./valuetype/) | RTTI bilgisi. |

## Ayrıca Bakınız

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
