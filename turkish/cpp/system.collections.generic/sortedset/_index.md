---
title: "System::Collections::Generic::SortedSet sınıfı"
linktitle: "SortedSet"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::SortedSet sınıfı. C++'ta SortedSet sınıfının ileri bildirimi."
type: docs
weight: 4900
url: /tr/cpp/system.collections.generic/sortedset/
---
## SortedSet class


[SortedSet](./) sınıfının ileri bildirimi.

```cpp
template<typename T>class SortedSet : public System::Collections::Generic::BaseSet<T, std::set<T, ComparerAdapter<T>, System::Details::CollectionHelpers::ContainerPointerMode<T>::allocator_type>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Max](./get_max/)() const | [SortedSet](./) içinde maksimum değeri alır. |
| [SortedSet](./sortedset/)() | RTTI bilgisi. |
| [SortedSet](./sortedset/)(int) | Belirtilen kapasiteyle boş bir küme oluşturur. |
| [SortedSet](./sortedset/)(const SharedPtr\<IComparer\<T\>\>\&) | Belirtilen eşitlik karşılaştırıcısını kullanan boş bir küme oluşturur. |
| [SortedSet](./sortedset/)(const SharedPtr\<IEnumerable\<T\>\>\&) | Sayılabilir değerler temelinde [SortedSet](./) oluşturur. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [BaseType](./basetype/) | Vase türü. |
| [ThisPtr](./thisptr/) | İşaretçi türü. |
| [ThisType](./thistype/) | Kendi tipi. |
## Açıklamalar


Sıralı nesneler kümesinin uygulanması. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığıt üzerinde ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

## Ayrıca Bakınız

* Class [BaseSet](../baseset/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
