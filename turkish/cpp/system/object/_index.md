---
title: "System::Object sınıfı"
linktitle: "Nesne"
second_title: "Aspose.Font C++ için"
description: "System::Object sınıfı. C#'ta mevcut olan System.Object sınıfı metodlarını kullanmayı sağlayan temel sınıf. Çevrilmiş ortamda kullanılan tüm önemsiz olmayan sınıflar C++'ta bundan türemelidir."
type: docs
weight: 5400
url: /tr/cpp/system/object/
---
## Object class


C#'ta mevcut olan [System.Object](./) sınıfı metodlarını kullanmayı sağlayan temel sınıf. Çevrilmiş ortamda kullanılan tüm önemsiz olmayan sınıflar bundan türemelidir.

```cpp
class Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Equals](./equals/)(ptr) | C# [Object.Equals](./equals/) semantiğini kullanarak nesneleri karşılaştırır. |
| static [Equals](./equals/)(T1 const\&, T2 const\&) | Referans tipi nesneleri C# tarzında karşılaştırır. |
| static [Equals](./equals/)(T1 const\&, T2 const\&) | Değer tipi nesneleri C# tarzında karşılaştırır. |
| static [Equals](./equals/)(float const\&, float const\&) | IEC 60559:1989'a göre NaN'in herhangi bir değere, NaN dahil, eşit olmamasına rağmen, iki NaN'in eşit kabul edildiği C# tarzı kayan nokta karşılaştırmasını taklit eder. |
| static [Equals](./equals/)(double const\&, double const\&) | IEC 60559:1989'a göre NaN'in herhangi bir değere, NaN dahil, eşit olmamasına rağmen, iki NaN'in eşit kabul edildiği C# tarzı kayan nokta karşılaştırmasını taklit eder. |
| virtual [FastCast](./fastcast/)(const Details::FastRttiBase\&, void **) const | Yalnızca dahili amaçlar için. |
| [GetCounter](./getcounter/)() | Nesneyle ilişkili referans sayacı veri yapısını alır. |
| virtual [GetHashCode](./gethashcode/)() const | C# [Object.GetHashCode()](./gethashcode/) metodunun benzeri. Özel nesnelerin hash'lenmesini sağlar. |
| virtual [GetType](./gettype/)() const | Nesnenin gerçek tipini alır. C# [System.Object.GetType()](./gettype/) çağrısının benzeri. |
| virtual [Is](./is/)(const TypeInfo\&) const | Nesnenin targetType tarafından tanımlanan tipin bir örneğini temsil edip etmediğini kontrol eder. C# 'is' operatörünün benzeri. |
| [Lock](./lock/)() | C# lock() ifadesinin kilitlemesini uygular. Doğrudan çağırın veya [LockContext](../lockcontext/) gözcü nesnesini kullanın. |
| virtual [MemberwiseClone](./memberwiseclone/)() const | C# [Object.MemberwiseClone()](./memberwiseclone/) metodunun benzeri. Özel tiplerin klonlanmasını sağlar. |
| [Object](./object/)() | Nesneyi oluşturur. Tüm dahili veri yapılarını başlatır. |
| [Object](./object/)(Object const\&) | Kopya yapıcı. Aslında hiçbir şeyi kopyalamaz, sadece yeni nesneyi başlatır ve alt sınıfların kopya yapımını sağlar. |
| [operator=](./operator=/)(Object const\&) | Atama operatörü. Aslında hiçbir şeyi kopyalamaz, sadece yeni nesneyi başlatır ve alt sınıfların kopya yapımını sağlar. |
| static [ReferenceEquals](./referenceequals/)(ptr const\&, ptr const\&) | Nesneleri referansına göre karşılaştırır. |
| static [ReferenceEquals](./referenceequals/)(T const\&, T const\&) | Nesneleri referansına göre karşılaştırır. |
| static [ReferenceEquals](./referenceequals/)(T const\&, std::nullptr_t) | Değer tipi nesneyi nullptr ile referans olarak karşılaştırır. |
| [ReferenceEquals](./referenceequals/)(String const\&, std::nullptr_t) | string ve nullptr durumu için [Object::ReferenceEquals](./referenceequals/) özelleştirmesi. |
| [ReferenceEquals](./referenceequals/)(String const\&, String const\&) | stringler durumu için [Object::ReferenceEquals](./referenceequals/) özelleştirmesi. |
| [RemovedSharedRefs](./removedsharedrefs/)(int) | Belirtilen değer kadar paylaşılan referans sayacını azaltır. |
| virtual [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [SharedCount](./sharedcount/)() const | Paylaşılan referans sayacının mevcut değerini alır. |
| [SharedRefAdded](./sharedrefadded/)() | Paylaşılan referans sayacını artırır. Doğrudan çağrılmamalıdır; bunun yerine akıllı işaretçiler veya ThisProtector kullanılmalıdır. |
| [SharedRefRemovedSafe](./sharedrefremovedsafe/)() | Paylaşılan referans sayacını azaltır ve döndürür. Doğrudan çağrılmamalıdır; bunun yerine akıllı işaretçiler veya ThisProtector kullanılmalıdır. |
| virtual [ToString](./tostring/)() const | C# [Object.ToString()](./tostring/) metodunun benzeri. Özel nesnelerin stringe dönüştürülmesini sağlar. |
| static [Type](./type/)() | C# typeof([System.Object](./)) yapısını uygular. |
| [Unlock](./unlock/)() | C# lock() ifadesinin kilidini açmayı uygular. Doğrudan çağırın veya [LockContext](../lockcontext/) gözcü nesnesini kullanın. |
| [WeakRefAdded](./weakrefadded/)() | Zayıf referans sayacını artırır. Doğrudan çağrılmamalıdır; bunun yerine akıllı işaretçiler veya ThisProtector kullanılmalıdır. |
| [WeakRefRemoved](./weakrefremoved/)() | Zayıf referans sayacını azaltır. Doğrudan çağrılmamalıdır; bunun yerine akıllı işaretçiler veya ThisProtector kullanılmalıdır. |
| virtual [~Object](./~object/)() | Nesneyi yok eder. Tüm iç veri yapılarını serbest bırakır. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [ptr](./ptr/) | Akıllı işaretçi türü için takma ad. |
## Açıklamalar


C# [System.Object](./) sınıfında bulunan yöntemlerin yanı sıra, çevrilen kod ortamına özgü bazı kavramların da desteklenmesini sağlar. Buna akıllı işaretçi sınıfları ([System::SmartPtr](../smartptr/), [System::WeakPtr](../weakptr/), [System::DynamicWeakPtr](../dynamicweakptr/)) tarafından kullanılan referans sayımı ve bellek yönetimi, hata ayıklama vb. ile ilgili diğer hizmetler dahildir.

Her [Object](./) iki referans sayacına sahiptir: paylaşılan referans sayacı ve zayıf referans sayacı. Zayıf referans sayacı her zaman [Object](./) içinde değil, ayrılmış bir veri yapısında depolanır; bu, zayıf işaretçilerin referans verilen nesneden daha uzun süre yaşamasını sağlar. Akıllı referans sayacı, ENABLE_EXTERNAL_REFCOUNT makrosunun durumuna bağlı olarak nesnenin içinde ya da aynı ayrılmış yapıda depolanır. Varsayılan olarak, hata ayıklama derlemelerinde etkindir ve yayın derlemelerinde devredışıdır. Akıllı işaretçi sayacı nesnenin içinde depolanıyorsa, ayrılmış veri yapısı yalnızca nesneye zayıf işaretçilerin varlığı durumunda oluşturulur. Aksi takdirde, nesneyle birlikte oluşturulur.

Tüm akıllı işaretçiler bu iki referans sayacını kullanır ve aynı tek sahiplik grubuna katkıda bulunur.

Eğer [Object](./) alt sınıfı yığıt (stack) üzerinde oluşturulursa, ona akıllı işaretçi oluşturulamaz; aksi takdirde yığıt silme sorunu ortaya çıkar.

Bu tip, değer tipi olarak yığıtta ya da [System::MakeObject()](../makeobject/) işleviyle yığıt dışı (heap) bellekte tahsis edilebilir. Nesne tahsis edildikten sonra, bu iki kullanım durumunu asla karıştırmayın: yığıtta tahsis edilmiş nesnelere yönelik [SmartPtr](../smartptr/) işaretçileri kullanmak kesinlikle yasaktır.
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
