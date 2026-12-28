---
title: "System::Array sınıfı"
linktitle: "Dizi"
second_title: "Aspose.Font C++ için"
description: "System::Array sınıfı. Dizi veri yapısını temsil eden sınıf. Bu sınıfın nesneleri yalnızca System::MakeArray() ve System::MakeObject() işlevleri kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 300
url: /tr/cpp/system/array/
---
## Array class


Dizi veri yapısını temsil eden sınıf. Bu sınıfın nesneleri yalnızca [System::MakeArray()](../makearray/) ve [System::MakeObject()](../makeobject/) işlevleri kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
template<typename T>class Array : public System::ArrayBase,
                                  public System::Collections::Generic::IList<T>,
                                  public System::Collections::Generic::IReadOnlyList<T>
```


| Parametre | Açıklama |
| --- | --- |
| T | Bir dizinin eleman tipi |
## Nested classes

* Class [Enumerator](./enumerator/)
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Add](./add/)(const T\&) override | Desteklenmiyor çünkü mevcut nesne tarafından temsil edilen dizi yalnızca okunur. |
| [Array](./array/)() | Boş bir dizi oluşturur. |
| [Array](./array/)(int, const T\&) | Doldurma yapıcı. |
| [Array](./array/)(typename std::enable_if\<std::is_arithmetic\<T\>::value\&&std::is_arithmetic\<ValueType\>::value\&&std::is_convertible\<ValueType, T\>::value, int\>::type, ValueType) | Doldurma yapıcı. |
| [Array](./array/)(int, const T) | Doldurma yapıcı. |
| [Array](./array/)(vector_t\&&) | Taşıma yapıcı. |
| [Array](./array/)(const vector_t\&) | Kopya yapıcı. |
| [Array](./array/)(const std::vector\<Q\>\&) | [Array](./) nesnesi oluşturur ve değerlerini, değer tipleri **T** ile aynı ancak **[UnderlyingType](./underlyingtype/)** tipinden farklı olan bir std::vector nesnesinden kopyalanan değerlerle doldurur. |
| [Array](./array/)(std::vector\<Q\>\&&) | [Array](./) nesnesi oluşturur ve değerlerini, değer tipleri **T** ile aynı ancak **[UnderlyingType](./underlyingtype/)** tipinden farklı olan bir std::vector nesnesinden taşınan değerlerle doldurur. |
| [Array](./array/)(std::initializer_list\<UnderlyingType\>) | [Array](./) nesnesi oluşturur ve değerlerini, **[UnderlyingType](./underlyingtype/)** tipinde elemanlar içeren belirtilen başlatıcı listeden alır. |
| [Array](./array/)(const std::array\<UnderlyingType, InitArraySize\>\&) | [Array](./) nesnesi oluşturur ve değerlerini, **[UnderlyingType](./underlyingtype/)** tipinde elemanlar içeren belirtilen diziden alır. |
| [Array](./array/)(std::initializer_list\<bool\>, int) | [Array](./) nesnesi oluşturur ve değerlerini, bool tipinde elemanlar içeren belirtilen başlatıcı listeden alır. |
| static [AsReadOnly](./asreadonly/)(const SharedPtr\<Array\<T\>\>\&) | Diziyi yalnızca okunabilir bir koleksiyona dönüştürür. |
| [begin](./begin/)() | Konteynerin ilk elemanına bir yineleyici döndürür. Konteyner boşsa, döndürülen yineleyici [end()](./end/) ile eşit olur. |
| [begin](./begin/)() const | const nitelikli konteynerin ilk elemanına bir yineleyici döndürür. Konteyner boşsa, döndürülen yineleyici [end()](./end/) ile eşit olur. |
| static [BinarySearch](./binarysearch/)(System::ArrayPtr\<T\>, const T\&) | Sıralı dizide ikili arama gerçekleştirir. |
| static [BinarySearch](./binarysearch/)(System::ArrayPtr\<T\>, const Y\&, const SharedPtr\<Collections::Generic::IComparer\<Z\>\>\&) | UYGULANMADI. |
| [cbegin](./cbegin/)() const | Konteynerin ilk const nitelikli elemanına bir yineleyici döndürür. Konteyner boşsa, döndürülen yineleyici [cend()](./cend/) ile eşit olur. |
| [cend](./cend/)() const | Konteynerin son elemanını takiben gelen elemanın yineleyicisini döndürür. Bu eleman bir yer tutucu görevi görür; ona erişmeye çalışmak tanımsız davranışa yol açar. |
| [Clear](./clear/)() override | Desteklenmiyor çünkü mevcut nesne tarafından temsil edilen dizi yalnızca okunur. |
| static [Clear](./clear/)(const ArrayPtr\<Type\>\&, int, int) | Belirtilen dizide **startIndex** indeksinden başlayarak **count** değeri varsayılan değerlerle değiştirir. |
| [Clone](./clone/)() | Diziyi kopyalar. |
| static [ConstrainedCopy](./constrainedcopy/)(const ArrayPtr\<SrcType\>\&, int64_t, const ArrayPtr\<DstType\>\&, int64_t, int64_t) | Belirtilen kaynaktan başlayarak bir [System.Array](./) içindeki öğe aralığını kopyalar. |
| [Contains](./contains/)(const T\&) const override | Belirtilen öğenin dizi içinde olup olmadığını belirler. |
| static [ConvertAll](./convertall/)(ArrayPtr\<InputType\>, Converter\<InputType, OutputType\>) | Yeni bir [Array](./) nesnesi oluşturur ve belirtilen dönüştürücü temsilcisi kullanılarak belirtilen diziden **OutputType** türüne dönüştürülen öğelerle doldurur. |
| static [ConvertAll](./convertall/)(ArrayPtr\<InputType\>, std::function\<OutputType(InputType)>) | Yeni bir [Array](./) nesnesi oluşturur ve belirtilen dönüştürücü işlev nesnesi kullanılarak belirtilen diziden **OutputType** türüne dönüştürülen öğelerle doldurur. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, const ArrayPtr\<DstType\>\&, int64_t) | Belirtilen sayıda öğeyi kaynak diziden hedef diziye kopyalar. |
| static [Copy](./copy/)(System::Details::ArrayView\<SrcType\>, const ArrayPtr\<DstType\>\&, int64_t) | Belirtilen sayıda öğeyi kaynak dizi görünümünden hedef diziye kopyalar. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, System::Details::ArrayView\<DstType\>, int64_t) | Belirtilen sayıda öğeyi kaynak diziden hedef dizi görünümüne kopyalar. |
| static [Copy](./copy/)(System::Details::ArrayView\<SrcType\>, System::Details::ArrayView\<DstType\>, int64_t) | Belirtilen sayıda öğeyi kaynak dizi görünümünden hedef dizi görünümüne kopyalar. |
| static [Copy](./copy/)(System::Details::StackArray\<SrcType, N\>\&, const ArrayPtr\<DstType\>\&, int64_t) | Belirtilen sayıda öğeyi yığındaki kaynak diziden hedef diziye kopyalar. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, System::Details::StackArray\<DstType, N\>\&, int64_t) | Belirtilen sayıda öğeyi kaynak diziden yığındaki hedef diziye kopyalar. |
| static [Copy](./copy/)(System::Details::StackArray\<SrcType, NS\>\&, System::Details::StackArray\<DstType, ND\>\&, int64_t) | Belirtilen sayıda öğeyi yığındaki kaynak diziden yığındaki hedef diziye kopyalar. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, int64_t, const ArrayPtr\<DstType\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak diziden hedef dizide belirtilen konuma kopyalar. |
| static [Copy](./copy/)(System::Details::ArrayView\<SrcType\>, int64_t, const ArrayPtr\<DstType\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak dizi görünümünden hedef dizide belirtilen konuma kopyalar. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, int64_t, System::Details::ArrayView\<DstType\>, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak diziden hedef dizi görünümünde belirtilen konuma kopyalar. |
| static [Copy](./copy/)(System::Details::ArrayView\<SrcType\>, int64_t, System::Details::ArrayView\<DstType\>, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak dizi görünümünden hedef dizi görünümünde belirtilen konuma kopyalar. |
| static [Copy](./copy/)(System::Details::StackArray\<SrcType, N\>\&, int64_t, const ArrayPtr\<DstType\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak yığındaki kaynak diziden hedef dizide belirtilen konuma kopyalar. |
| static [Copy](./copy/)(const ArrayPtr\<SrcType\>\&, int64_t, System::Details::StackArray\<DstType, N\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak diziden yığındaki hedef dizide belirtilen konuma kopyalar. |
| static [Copy](./copy/)(System::Details::StackArray\<SrcType, NS\>\&, int64_t, System::Details::StackArray\<DstType, ND\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak yığındaki kaynak diziden yığındaki hedef dizide belirtilen konuma kopyalar. |
| static [Copy](./copy/)(System::Details::ArrayView\<SrcType\>\&, int64_t, System::Details::StackArray\<DstType, ND\>\&, int64_t, int64_t) | Belirtilen sayıda öğeyi, belirtilen indeksten başlayarak kaynak dizi görünümünden yığındaki hedef dizide belirtilen konuma kopyalar. |
| [CopyTo](./copyto/)(ArrayPtr\<T\>, int) override | Mevcut dizinin tüm öğelerini belirtilen hedef diziye kopyalar. Öğeler, arrayIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir. |
| [CopyTo](./copyto/)(const ArrayPtr\<DstType\>\&, int64_t) const | Mevcut dizinin tüm öğelerini belirtilen hedef diziye kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir. |
| [CopyTo](./copyto/)(const System::Details::ArrayView\<DstType\>\&, int64_t) const | Mevcut dizinin tüm öğelerini belirtilen hedef dizi görünümüne kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef dizi görünümüne eklenir. |
| [CopyTo](./copyto/)(const ArrayPtr\<DstType\>\&, int64_t, int64_t, int64_t) const | Belirtilen sayıda öğeyi, belirtilen konumdan başlayarak mevcut diziden belirtilen hedef diziye kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir. |
| [CopyTo](./copyto/)(const System::Details::ArrayView\<DstType\>\&, int64_t, int64_t, int64_t) const | Belirtilen sayıda öğeyi, belirtilen konumdan başlayarak mevcut diziden belirtilen hedef dizi görünümüne kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef dizi görünümüne eklenir. |
| [Count](./count/)() const | Dizinin tüm boyutlarındaki tüm öğelerin toplam sayısını temsil eden bir sayı döndürür. |
| [crbegin](./crbegin/)() const | Ters çevrilmiş kapsayıcının ilk öğesine bir ters yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının son öğesine karşılık gelir. Kapsayıcı boşsa, döndürülen yineleyici [crend()](./crend/) ile eşittir. |
| [crend](./crend/)() const | Ters çevrilmiş kapsayıcının son öğesini izleyen öğeye bir ters yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının ilk öğesinden önceki öğeye karşılık gelir. Bu öğe bir yer tutucu görevi görür, ona erişmeye çalışmak tanımsız davranışa yol açar. |
| [data](./data/)() | Dizi öğelerini depolamak için kullanılan iç veri yapısına bir referans döndürür. |
| [data](./data/)() const | Dizi öğelerini depolamak için kullanılan iç veri yapısına sabit bir referans döndürür. |
| [data_ptr](./data_ptr/)() | Dizi öğelerinin depolandığı bellek tamponunun başlangıcına ham bir işaretçi döndürür. |
| [data_ptr](./data_ptr/)() const | Dizi öğelerinin depolandığı bellek tamponunun başlangıcına sabit bir ham işaretçi döndürür. |
| static [Empty](../arraybase/empty/)() | Boş bir dizi döndürür. |
| [end](./end/)() | Konteynerin son elemanını takiben gelen elemanın yineleyicisini döndürür. Bu eleman bir yer tutucu görevi görür; ona erişmeye çalışmak tanımsız davranışa yol açar. |
| [end](./end/)() const | const nitelikli kapsayıcının son öğesini izleyen öğeye bir yineleyici döndürür. Bu öğe bir yer tutucu görevi görür; ona erişmeye çalışmak tanımsız davranışa yol açar. |
| static [Exists](./exists/)(ArrayPtr\<T\>, std::function\<bool(T)>) | Belirtilen [Array](./) nesnesinin, belirtilen koşulu sağlayan bir öğe içerip içermediğini belirler. |
| static [Find](./find/)(System::ArrayPtr\<T\>, System::Predicate\<T\>) | Belirtilen dizide, belirtilen koşulun şartlarını sağlayan ilk öğeyi arar. |
| static [FindAll](./findall/)(System::ArrayPtr\<T\>, System::Predicate\<T\>) | Belirtilen koşul tarafından tanımlanan şartları karşılayan tüm öğeleri alır. |
| static [FindIndex](./findindex/)(System::ArrayPtr\<T\>, System::Predicate\<T\>) | Belirtilen dizide, belirtilen koşulun şartlarını sağlayan ilk öğeyi arar. |
| static [ForEach](./foreach/)(const ArrayPtr\<T\>\&, System::Action\<T\>) | Belirtilen dizinin her bir öğesi üzerinde belirtilen eylemi gerçekleştirir. |
| [get_Count](./get_count/)() const override | Dizinin boyutunu döndürür. |
| [get_IsReadOnly](./get_isreadonly/)() const override | Dizinin yalnızca okunur olup olmadığını gösterir. |
| [get_Length](./get_length/)() const override | Dizinin tüm boyutlarındaki tüm öğelerin toplam sayısını temsil eden 32-bit tamsayı döndürür. |
| [get_LongLength](./get_longlength/)() const | Dizinin tüm boyutlarındaki tüm öğelerin toplam sayısını temsil eden 64-bit tamsayı döndürür. |
| [get_Rank](./get_rank/)() const | UYGULANMADI. |
| [GetEnumerator](./getenumerator/)() override | Mevcut nesne tarafından temsil edilen dizinin öğelerine IEnumerator arayüzü sağlayan [Enumerator](./enumerator/) nesnesine bir işaretçi döndürür. |
| [GetLength](./getlength/)(int) | Belirtilen boyuttaki öğe sayısını döndürür. |
| [GetLongLength](./getlonglength/)(int) | Belirtilen boyuttaki öğe sayısını 64-bit tamsayı olarak döndürür. |
| [GetLowerBound](./getlowerbound/)(int) const | Belirtilen boyutun alt sınırını döndürür. |
| [GetSizeTLength](./getsizetlength/)() const | Dizinin tüm boyutlarındaki tüm öğelerin toplam sayısını temsil eden bir std::size_t değişkeni döndürür. |
| [GetUpperBound](./getupperbound/)(int) | Belirtilen boyutun üst sınırını döndürür. |
| [idx_get](./idx_get/)(int) const override | Belirtilen indeksteki öğeyi döndürür. |
| [idx_set](./idx_set/)(int, T) override | Belirtilen değeri, belirtilen indeksteki dizi öğesi olarak ayarlar. |
| [IndexOf](./indexof/)(const T\&) const override | Dizide belirtilen öğenin ilk ortaya çıkışının indeksini belirler. |
| static [IndexOf](./indexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&) | Dizide belirtilen öğenin ilk oluşumunun dizinini belirler. |
| static [IndexOf](./indexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) | Belirtilen dizinden başlayarak dizide belirtilen öğenin ilk oluşumunun dizinini belirler. |
| static [IndexOf](./indexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) | Başlangıç dizini ve aralıktaki öğe sayısı ile belirtilen dizi aralığında, belirtilen öğenin ilk oluşumunun dizinini belirler. |
| [Init](./init/)(const T) | Geçerli nesne tarafından temsil edilen diziyi belirtilen diziden gelen değerlerle doldurur. |
| [Initialize](./initialize/)() | **T** tipinde varsayılan oluşturulmuş nesnelerle diziyi doldurur. |
| [Insert](./insert/)(int, const T\&) override | Geçerli nesne tarafından temsil edilen dizi yalnızca okunabilir olduğundan desteklenmez. |
| static [LastIndexOf](./lastindexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) | Başlangıç dizini ve aralıktaki öğe sayısı ile belirtilen dizi aralığında, belirtilen öğenin son oluşumunun dizinini belirler. |
| static [LastIndexOf](./lastindexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) | Belirtilen dizinden başlayarak dizide belirtilen öğenin son oluşumunun dizinini belirler. |
| static [LastIndexOf](./lastindexof/)(const ArrayPtr\<ArrayType\>\&, const ValueType\&) | Dizide belirtilen öğenin son oluşumunun dizinini belirler. |
| [Max](./max/)() const | Elemanları karşılaştırmak için [operator<()](../operator_/) kullanan dizideki en büyük öğeyi bulur. |
| [Min](./min/)() const | Elemanları karşılaştırmak için [operator<()](../operator_/) kullanan dizideki en küçük öğeyi bulur. |
| [operator[]](./operator[]/)(int) | Belirtilen dizindeki bir öğeyi döndürür. |
| [operator[]](./operator[]/)(int) const | Belirtilen dizindeki bir öğeyi döndürür. |
| [raw_data_ptr](./raw_data_ptr/)() override | Tek boyutlu dizinin ilk öğesine işaretçi döndürür. Çok boyutlu diziler için sonuç tanımsızdır. |
| [rbegin](./rbegin/)() | Ters çevrilmiş kapsayıcının ilk öğesine ters bir yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının son öğesine karşılık gelir. Kapsayıcı boşsa, döndürülen yineleyici [rend()](./rend/) değerine eşittir. |
| [rbegin](./rbegin/)() const | Ters çevrilmiş kapsayıcının ilk öğesine ters bir yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının son öğesine karşılık gelir. Kapsayıcı boşsa, döndürülen yineleyici [rend()](./rend/) değerine eşittir. |
| [Remove](./remove/)(const T\&) override | Desteklenmiyor çünkü mevcut nesne tarafından temsil edilen dizi yalnızca okunur. |
| [RemoveAt](./removeat/)(int) override | Geçerli nesne tarafından temsil edilen dizi yalnızca okunabilir olduğundan desteklenmez. |
| [rend](./rend/)() | Ters çevrilmiş kapsayıcının son öğesini izleyen öğeye bir ters yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının ilk öğesinden önceki öğeye karşılık gelir. Bu öğe bir yer tutucu görevi görür, ona erişmeye çalışmak tanımsız davranışa yol açar. |
| [rend](./rend/)() const | Ters çevrilmiş kapsayıcının son öğesini izleyen öğeye bir ters yineleyici döndürür. Bu, ters çevrilmemiş kapsayıcının ilk öğesinden önceki öğeye karşılık gelir. Bu öğe bir yer tutucu görevi görür, ona erişmeye çalışmak tanımsız davranışa yol açar. |
| static [Resize](./resize/)(ArrayPtr\<Type\>\&, int) | Belirtilen dizinin boyutunu belirtilen değere değiştirir veya belirtilen boyutta yeni bir dizi oluşturur. |
| static [Reverse](./reverse/)(const ArrayPtr\<Type\>\&) | Belirtilen dizideki öğeleri tersine çevirir. |
| static [Reverse](./reverse/)(const ArrayPtr\<Type\>\&, int, int) | Belirtilen dizideki bir öğe aralığını tersine çevirir. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Dizinin saklanan işaretçileri zayıf olarak ele almasını sağlar (uygunsa). |
| [SetValue](./setvalue/)(const T\&, int) | Belirtilen dizindeki öğenin değerini ayarlar. |
| static [Sort](./sort/)(const ArrayPtr\<Type\>\&) | Belirtilen dizideki öğeleri varsayılan karşılaştırıcıyı kullanarak sıralar. |
| static [Sort](./sort/)(const ArrayPtr\<Type\>\&, int, int) | Belirtilen dizideki bir öğe aralığını varsayılan karşılaştırıcıyı kullanarak sıralar. |
| static [Sort](./sort/)(const ArrayPtr\<Type\>\&, const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\&) | Belirtilen dizideki öğeleri belirtilen karşılaştırıcıyı kullanarak sıralar. |
| static [Sort](./sort/)(const ArrayPtr\<Type\>\&, const SharedPtr\<System::Collections::Generic::IComparer\<Y\>\>\&) | UYGULANMADI. |
| static [Sort](./sort/)(const ArrayPtr\<Type\>\&, const System::Comparison\<T\>\&) | Belirtilen dizideki öğeleri belirtilen karşılaştırmayı kullanarak sıralar. |
| static [Sort](./sort/)(const ArrayPtr\<TKey\>\&, const ArrayPtr\<TValue\>\&) | Anahtarları içeren bir dizi ve diğer dizi - karşılık gelen öğeler - anahtarları içeren dizinin değerlerine göre, öğeler operator< kullanılarak karşılaştırılarak iki diziyi sıralar. |
| static [Sort](./sort/)(const ArrayPtr\<TKey\>\&, const ArrayPtr\<TValue\>\&, int, int) | Anahtarları içeren bir dizi ve diğer dizi - karşılık gelen öğeler - anahtarları içeren dizinin değerlerine göre, öğeler varsayılan karşılaştırıcıyla karşılaştırılarak iki diziyi sıralar. |
| static [TrueForAll](./trueforall/)(System::ArrayPtr\<T\>, System::Predicate\<T\>) | Belirtilen dizideki tüm öğelerin, belirtilen koşul tarafından tanımlanan koşulları karşılayıp karşılamadığını belirler. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Mevcut kapsayıcı için begin const yineleyicisinin uygulamasını alır. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Mevcut kapsayıcı için begin yineleyicisinin uygulamasını alır. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Mevcut kapsayıcı için end const yineleyicisinin uygulamasını alır. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Mevcut kapsayıcı için end yineleyicisinin uygulamasını alır. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [const_iterator](./const_iterator/) | Const yineleyici türü. |
| [const_reverse_iterator](./const_reverse_iterator/) | Sabit ters yineleyici türü. |
| [EnumerablePtr](./enumerableptr/) | Tür **T** öğeleri içeren IEnumerable nesnesine işaret eden paylaşımlı gösterici türü için bir takma addır. |
| [EnumeratorPtr](./enumeratorptr/) | Tür **T** öğeleri içeren IEnumerator nesnesine işaret eden paylaşımlı gösterici türü için bir takma addır. |
| [iterator](./iterator/) | Yineleyici türü. |
| [reverse_iterator](./reverse_iterator/) | Ters yineleyici türü. |
| [UnderlyingType](./underlyingtype/) | Dizinin her bir öğesini temsil etmek için kullanılan tür için bir takma addır. |
| [ValueType](./valuetype/) | Dizinin öğelerinin türü için bir takma addır. |
## Açıklamalar



```cpp
#include <system/array.h>
#include <system/smart_ptr.h>

using namespace System;

void Print(const SmartPtr<Array<int32_t>> &arrayPtr)
{
  for (auto item: arrayPtr)
  {
    std::cout << item << ' ';
  }
  std::cout << std::endl;
}

int main()
{
  // Diziyi oluştur ve doldur.
  auto arrayPtr = MakeObject<Array<int32_t>>(5, 0);
  for (auto i = 0; i < arrayPtr->get_Length(); ++i)
  {
    arrayPtr[i] = 5 - i;
  }

  // Dizi öğelerini yazdır.
  Print(arrayPtr);

  // Dizi öğelerini artan sırayla sıralayın.
  Array<int32_t>::Sort(arrayPtr);

  // Dizi öğelerini yazdır.
  Print(arrayPtr);

  // Dizi öğelerinin sayısını yazdır.
  std::cout << arrayPtr->get_Length() << std::endl;

  // 4'e eşit olan öğenin indeksini yazdır.
  std::cout << arrayPtr->IndexOf(4) << std::endl;

  // Diziyi yeniden boyutlandır.
  Array<int32_t>::Resize(arrayPtr, 3);

  // Dizi öğelerini yazdır.
  Print(arrayPtr);

  return 0;
}
/*
This code example produces the following output:
5 4 3 2 1
1 2 3 4 5
5
3
1 2 3
*/
```

## Ayrıca Bakınız

* Class [ArrayBase](../arraybase/)
* Class [IList](../../system.collections.generic/ilist/)
* Class [IReadOnlyList](../../system.collections.generic/ireadonlylist/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
