---
title: "System::Collections::Generic::HashSet sınıfı"
linktitle: "HashSet"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::HashSet sınıfı. C++'da HashSet sınıfının ileri bildirimidir."
type: docs
weight: 1800
url: /tr/cpp/system.collections.generic/hashset/
---
## HashSet class


İleri bildirim: [HashSet](./) sınıfı.

```cpp
template<typename T>class HashSet : public System::Collections::Generic::BaseSet<T, std::unordered_set<T, EqualityComparerHashAdapter<T>, EqualityComparerAdapter<T>, System::Details::CollectionHelpers::ContainerPointerMode<T>::allocator_type>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [HashSet](./hashset/)() | RTTI bilgisi. |
| [HashSet](./hashset/)(int) | Belirtilen kapasiteyle boş bir küme oluşturur. |
| [HashSet](./hashset/)(const SharedPtr\<IEqualityComparer\<T\>\>\&) | Belirtilen eşitlik karşılaştırıcısını kullanan boş bir küme oluşturur. |
| [HashSet](./hashset/)(const SharedPtr\<IEnumerable\<T\>\>\&) | Yineleyebilir değerler temelinde bir hashset oluşturur. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [BaseType](./basetype/) | Temel tip. |
| [ThisPtr](./thisptr/) | İşaretçi türü. |
| [ThisType](./thistype/) | Kendi tipi. |
## Açıklamalar


Kümeyi hashleme temelli olarak uygular. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığına (stack) ya da operator new ile oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

## Ayrıca Bakınız

* Class [BaseSet](../baseset/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
