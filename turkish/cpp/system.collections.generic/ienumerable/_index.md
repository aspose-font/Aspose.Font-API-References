---
title: "System::Collections::Generic::IEnumerable sınıfı"
linktitle: "IEnumerable"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable sınıfı. C++'ta içerdiği elemanlar üzerinde enumerator sağlayan nesnenin arayüzü."
type: docs
weight: 2300
url: /tr/cpp/system.collections.generic/ienumerable/
---
## IEnumerable class


İçerilen öğeler üzerinde yineleyici sağlayan nesnenin arabirimi.

```cpp
template<typename T>class IEnumerable : public virtual System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Öğe türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [begin](./begin/)() | Koleksiyonun (varsa) ilk elemanına işaret eden iteratörü alır. Bu iteratör, [GetEnumerator()](./getenumerator/) bir T kopya-nesnesi döndürdüğü için referans verilen nesneyi değiştirmek amacıyla kullanılamaz. |
| [begin](./begin/)() const | Koleksiyonun const nitelikli örneğinin (varsa) ilk elemanına işaret eden yineleyiciyi alır. |
| [cbegin](./cbegin/)() const | Koleksiyonun (varsa) ilk const nitelikli elemanına işaret eden yineleyiciyi alır. |
| [cend](./cend/)() const | Koleksiyonun (varsa) son const nitelikli elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| [end](./end/)() | Koleksiyonun (varsa) son elemanından hemen sonrasına işaret eden iteratörü alir. Bu iteratör, [GetEnumerator()](./getenumerator/) bir T kopya-nesnesi döndürdüğü için referans verilen nesneyi değiştirmek amacıyla kullanılamaz. |
| [end](./end/)() const | Koleksiyonun const nitelikli örneğinin (varsa) son elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| virtual [GetEnumerator](./getenumerator/)() | Enumeratörü alır. |
| [LINQ_Aggregate](./linq_aggregate/)(const Func\<T, T, T\>\&) | Bir dizi üzerinde bir biriktirici fonksiyon uygular. |
| [LINQ_All](./linq_all/)(std::function\<bool(T)>) | Bir dizinin tüm elemanlarının bir koşulu sağlayıp sağlamadığını belirler. |
| [LINQ_Any](./linq_any/)() | Bir dizinin herhangi bir eleman içerip içermediğini belirler. |
| [LINQ_Any](./linq_any/)(std::function\<bool(T)>) | Bir dizideki herhangi bir elemanın var olup olmadığını veya bir koşulu sağlayıp sağlamadığını belirler. |
| [LINQ_Average](./linq_average/)() | Sayısal değerlerden oluşan bir dizinin ortalamasını hesaplar. |
| [LINQ_Average](./linq_average/)(const Func\<T, ResultType\>\&) | Girdi dizisinin her elemanına bir dönüşüm fonksiyonu uygulayarak elde edilen değerlerden oluşan bir dizinin ortalamasını hesaplar. |
| [LINQ_Average](./linq_average/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Cast](./linq_cast/)() | Elemanları belirtilen türe dönüştürür. |
| [LINQ_Cast](./linq_cast/)() |  |
| [LINQ_Concat](./linq_concat/)(SharedPtr\<IEnumerable\<T\>\>) | İki diziyi birleştirir. |
| [LINQ_Contains](./linq_contains/)(T) | Bir dizinin belirtilen bir değeri içerip içermediğini belirler. |
| [LINQ_Count](./linq_count/)() | Dizideki eleman sayısını döndürür (doğrudan sayma yoluyla hesaplanır). |
| [LINQ_Count](./linq_count/)(const Func\<T, bool\>\&) | Belirtilen koşulu sağlayan dizideki öğelerin sayısını döndürür. |
| [LINQ_Distinct](./linq_distinct/)() | Değerleri karşılaştırmak için varsayılan eşitlik karşılaştırıcısını kullanarak bir diziden benzersiz öğeleri döndürür. |
| [LINQ_ElementAt](./linq_elementat/)(int) | Bir dizide belirtilen indeksteki öğeyi döndürür. |
| [LINQ_ElementAtOrDefault](./linq_elementatordefault/)(int) | Bir dizide belirtilen indeksteki öğeyi döndürür. |
| [LINQ_First](./linq_first/)() | Bir dizinin ilk öğesini döndürür. |
| [LINQ_First](./linq_first/)(const Func\<T, bool\>\&) | Belirtilen koşulu sağlayan bir dizinin ilk öğesini döndürür. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)() | Bir dizinin ilk öğesini döndürür; dizi boşsa varsayılan bir değer döndürür. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)(std::function\<bool(T)>) | Koşulu sağlayan dizinin ilk öğesini döndürür; böyle bir öğe bulunamazsa varsayılan bir değer döndürür. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>) | Bir dizinin öğelerini gruplar. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>, System::Func\<T, Element\>) | Bir dizinin öğelerini gruplar. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>) |  |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>, System::Func\<Source, Element\>) |  |
| [LINQ_Last](./linq_last/)() | Bir dizinin son öğesini döndürür. |
| [LINQ_LastOrDefault](./linq_lastordefault/)() | Bir dizinin son öğesini döndürür; dizi boşsa varsayılan bir değer döndürür. |
| [LINQ_Max](./linq_max/)() | Dizinin en büyük öğesini döndürür. |
| [LINQ_Max](./linq_max/)(const Func\<T, ResultType\>\&) | Genel bir dizideki her öğeye bir dönüşüm işlevi uygular ve elde edilen en büyük değeri döndürür. |
| [LINQ_Max](./linq_max/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Min](./linq_min/)() | Dizinin en küçük öğesini döndürür. |
| [LINQ_Min](./linq_min/)(const Func\<T, ResultType\>\&) | Genel bir dizideki her öğeye bir dönüşüm işlevi uygular ve elde edilen en küçük değeri döndürür. |
| [LINQ_Min](./linq_min/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_OfType](./linq_oftype/)() | Dizinin öğelerini belirtilen türe göre filtreler. |
| [LINQ_OfType](./linq_oftype/)() |  |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<T, Key\>\&) | keySelector tarafından seçilen anahtar değerlerine göre bir dizinin öğelerini artan sırada sıralar. |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<Source, Key\>\&) |  |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<T, Key\>\&) | keySelector tarafından seçilen anahtar değerlerine göre bir dizinin öğelerini azalan sırada sıralar. |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<Source, Key\>\&) |  |
| [LINQ_Reverse](./linq_reverse/)() | Bir dizideki öğelerin sırasını tersine çevirir. |
| [LINQ_Select](./linq_select/)(const Func\<T, ResultType\>\&) | Bir dizinin öğelerini dönüştürür. |
| [LINQ_Select](./linq_select/)(const Func\<T, int32_t, ResultType\>\&) | Bir dizinin her öğesini, öğenin indeksini ekleyerek yeni bir forma dönüştürür. |
| [LINQ_Select](./linq_select/)(const Func\<Source, Result\>\&) |  |
| [LINQ_Select](./linq_select/)(const Func\<Source, int32_t, Result\>\&) |  |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<T, SharedPtr\<IEnumerable\<ResultType\>\>\>\&) | Bir dizinin her öğesini projeler ve ortaya çıkan dizileri tek bir dizi içinde birleştirir. |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<Source, SharedPtr\<IEnumerable\<Result\>\>\>\&) |  |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>, const SharedPtr\<IEqualityComparer\<T\>\>\&) | İki diziyi karşılaştırır. |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>) | İki diziyi karşılaştırır. |
| [LINQ_Single](./linq_single/)() | Dizinin tek öğesini döndürür ve sıfır ya da birden fazla öğe varsa bir istisna fırlatır. |
| [LINQ_Single](./linq_single/)(const Func\<T, bool\>\&) | Koşulu sağlayan dizinin tek öğesini döndürür ve sıfır ya da birden fazla böyle öğe varsa bir istisna fırlatır. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)() | Dizinin tek öğesini döndürür; sıfır ya da birden fazla öğe varsa varsayılan bir değer döndürür. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)(const Func\<T, bool\>\&) | Koşulu sağlayan dizinin tek elemanını döndürür; eğer sıfır ya da birden fazla böyle eleman varsa varsayılan değeri döndürür. |
| [LINQ_Skip](./linq_skip/)(int32_t) | Bir dizinin başlangıcından belirtilen sayıda ardışık elemanı atlar ve geri kalanını döndürür. |
| [LINQ_Sum](./linq_sum/)() | Dizideki tüm elemanların toplamını hesaplar. |
| [LINQ_Sum](./linq_sum/)(const Func\<T, ResultType\>\&) | Dizideki tüm elemanların toplamını hesaplar. |
| [LINQ_Sum](./linq_sum/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Take](./linq_take/)(int32_t) | Bir dizinin başlangıcından belirtilen sayıda ardışık elemanı döndürür. |
| [LINQ_ToArray](./linq_toarray/)() | Bir diziden dizi oluşturur. |
| [LINQ_ToList](./linq_tolist/)() | Bir diziden [List<T>](../list/) oluşturur. |
| [LINQ_Where](./linq_where/)(std::function\<bool(T)>) | Bir diziyi belirtilen koşula göre filtreler. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) | Belirtilen fonksiyonu iki dizinin karşılık gelen elemanlarına uygular ve sonuçların bir dizisini üretir. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) |  |
| virtual [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const | Mevcut kapsayıcı için begin const yineleyicisinin uygulamasını alır. |
| virtual [virtualizeBeginIterator](./virtualizebeginiterator/)() | Mevcut kapsayıcı için begin yineleyicisinin uygulamasını alır. |
| virtual [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const | Mevcut kapsayıcı için end const yineleyicisinin uygulamasını alır. |
| virtual [virtualizeEndIterator](./virtualizeenditerator/)() | Mevcut kapsayıcı için end yineleyicisinin uygulamasını alır. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [const_iterator](./const_iterator/) | Const yineleyici türü. |
| [IEnumeratorType](./ienumeratortype/) | RTTI bilgisi. |
| [iterator](./iterator/) | Yineleyici türü. |
| [ValueType](./valuetype/) |  |
| [virtualized_iterator](./virtualized_iterator/) | İç yineleyicinin temel tipi. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | İç yineleyicinin eleman tipi. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
