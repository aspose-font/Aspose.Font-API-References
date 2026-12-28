---
title: "System::Collections::Generic::IDictionary class"
linktitle: "IDictionary"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IDictionary sınıfı. Sözlük benzeri kapsayıcılar için bir arayüz. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek asla yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 2200
url: /tr/cpp/system.collections.generic/idictionary/
---
## IDictionary class


Dictionary benzeri kapsayıcılar için bir arayüz. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek asla yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
template<typename TKey,typename TValue>class IDictionary : public System::Collections::Generic::ICollection<KeyValuePair<TKey, TValue>>
```


| Parametre | Açıklama |
| --- | --- |
| TKey | Anahtar türü. |
| TValue | Değer tipi. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Add](./add/)(const TKey\&, const TValue\&) | Konteynere anahtar-değer çifti ekler. |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | Konteynerin anahtar içerip içermediğini kontrol eder. |
| [CopyTo](./copyto/)(ArrayPtr\<KeyValuePair\<TKey, TValue\>\>, int) override | Sözlüğün içeriğini mevcut dizi elemanlarına kopyalar. |
| virtual [get_Count](./get_count/)() const | get_Count üye işlevini ortaya çıkarır. |
| [get_IsFixedSize](./get_isfixedsize/)() const | Koleksiyon boyutunun sabit olup olmadığını kontrol eder. |
| [get_IsSynchronized](./get_issynchronized/)() const | Kapsayıcının çok iş parçacıklı güvenli olup olmadığını kontrol eder. |
| virtual [get_Keys](./get_keys/)() const | Anahtar koleksiyonuna erişir. |
| virtual [get_Values](./get_values/)() const | Değer koleksiyonuna erişir. |
| virtual [GetValueOrDefault](./getvalueordefault/)(const TKey\&) const | Bulunursa değeri döndürür; aksi takdirde **Value()** döndürür. |
| virtual [GetValueOrDefault](./getvalueordefault/)(const TKey\&, const TValue\&) const | Bulunursa değeri döndürür; aksi takdirde **defaultValue** döndürür. |
| virtual [GetValueOrNull](./getvalueornull/)(const TKey\&) const | Bulunursa değeri döndürür; aksi takdirde **null** döndürür, yalnızca referans tipleri için anlamlıdır. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Alıcı işlev. |
| virtual [idx_set](./idx_set/)(const TKey\&, TValue) | Ayarlayıcı işlev. |
| virtual [Remove](./remove/)(const TKey\&) | Anahtarı konteynerden kaldırır. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Değeri arar ve bulunursa getirir. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [BaseType](./basetype/) | RTTI bilgisi. |
| [KeyValuePairType](./keyvaluepairtype/) | Anahtar-değer çifti türü. |

## Ayrıca Bakınız

* Class [ICollection](../icollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
