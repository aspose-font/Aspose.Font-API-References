---
title: "System::SmartPtr sınıfı"
linktitle: "SmartPtr"
second_title: "Aspose.Font C++ için"
description: "System::SmartPtr sınıfı. Yığın üzerinde ayrılan tipleri saran bir gösterici sınıfı. Object sınıfını miras alan sınıfların belleğini yönetmek için kullanın. Bu gösterici türü, iç içe gösterici (intrusive pointer) semantiğini izler. Referans sayacı ya Object içinde ya da Object örneğine sıkı bağlanmış bir sayaç yapısında tutulur. Her durumda, tüm SmartPtr örnekleri, nasıl oluşturulurlarsa oluştursunlar, std::shared_ptr sınıfının davranışının aksine tek sahiplik grubu oluşturur. Ham göstericiyi SmartPtr'e dönüştürmek, aynı nesneye ortak referansları tutan diğer SmartPtr örnekleri olduğu sürece güvenlidir. SmartPtr sınıfı örneği iki durumdan birinde olabilir: paylaşımlı gösterici ve zayıf gösterici. Nesneyi canlı tutmak için paylaşımlı referans sayısının pozitif olması gerekir. Hem zayıf hem de paylaşımlı göstericiler, işaret edilen nesneye (metot çağırmak, alanları okumak ya da yazmak vb.) erişmek için kullanılabilir, ancak zayıf göstericiler paylaşımlı gösterici referans sayımına katılmaz. Nesne, ona ait son ''shared'' SmartPtr göstericisi yok edildiğinde silinir. Bu yüzden, nesne oluşturulurken ya da yok edilirken başka paylaşımlı SmartPtr göstericisi bulunmadığından emin olun (ör. nesne yapısı sırasında). Bu sorunu düzeltmek için System::Object::ThisProtector koruma nesnelerini (C++ kodunda) veya CppCTORSelfReference ya da CppSelfReference özniteliğini (çevirilen C# kodunda) kullanın. Benzer şekilde, döngüsel referansları kırmak için System::WeakPtr gösterici sınıfını veya System::SmartPtrMode::Weak gösterici modunu (C++ kodunda) ya da CppWeakPtr özniteliğini (çevirilen C# kodunda) kullanın. İki ya da daha fazla nesne ''shared'' göstericilerle birbirine referans verirse, hiç silinmezler. İşaretçi türü (zayıf ya da paylaşımlı) çalışma zamanında değiştirilmesi gerekiyorsa, System::SmartPtr<T>::set_Mode() metodunu veya System::DynamicWeakPtr sınıfını kullanın. SmartPtr sınıfı hiçbir sanal metoda sahip değildir. Kendi bellek yönetim stratejinizi oluşturuyorsanız yalnızca o zaman miras almanız gerekir. Bu tip, diğer nesnelerin silinmesini yönetmek için bir göstericidir. C++'da yığına (stack) allocate edilmeli ve fonksiyonlara değer ya da const referans olarak geçirilmelidir."
type: docs
weight: 6400
url: /tr/cpp/system/smartptr/
---
## SmartPtr class


Yığın üzerinde tahsis edilen tipleri saran bir işaretçi sınıfı. Bu sınıfı, [Object](../object/) sınıfını miras alan sınıfların belleğini yönetmek için kullanın. Bu işaretçi türü, iç içe işaretçi (intrusive pointer) semantiğini izler. Referans sayacı, ya [Object](../object/) içinde ya da [Object](../object/) örneğine sıkı bir şekilde bağlı sayaç yapısında depolanır. Her durumda, tüm [SmartPtr](./) örnekleri, nasıl oluşturulurlarsa oluştursunlar tek bir sahiplik grubu oluşturur; bu, std::shared_ptr sınıfının davranışının aksine bir durumdur. Ham işaretçiyi [SmartPtr](./) tipine dönüştürmek, aynı nesneye ortak referanslar tutan başka [SmartPtr](./) örnekleri olduğu sürece güvenlidir. [SmartPtr](./) sınıf örneği iki durumdan birinde olabilir: paylaşımlı işaretçi ve zayıf işaretçi. Nesnenin yaşamını sürdürmek için, ona olan paylaşımlı referans sayısının pozitif olması gerekir. Hem zayıf hem de paylaşımlı işaretçiler, işaret edilen nesneye (metot çağırmak, alanları okumak veya yazmak vb.) erişmek için kullanılabilir, ancak zayıf işaretçiler paylaşımlı işaretçi referans sayımına katılmaz. [Object](../object/), ona olan son 'shared' [SmartPtr](./) işaretçisi yok edildiğinde silinir. Bu nedenle, nesnenin başka bir paylaşımlı [SmartPtr](./) işaretçisi bulunmadığında, örneğin nesne oluşturulurken veya yok edilirken, bu durumun gerçekleşmediğinden emin olun. Bu sorunu çözmek için System::Object::ThisProtector koruma nesnelerini (C++ kodunda) veya CppCTORSelfReference ya da CppSelfReference özniteliğini (çevirilen C# kodunda) kullanın. Benzer şekilde, döngüsel referansları kırmak için [System::WeakPtr](../weakptr/) işaretçi sınıfını veya [System::SmartPtrMode::Weak](../smartptrmode/) işaretçi modunu (C++ kodunda) ya da CppWeakPtr özniteliğini (çevirilen C# kodunda) kullanın. İki veya daha fazla nesne, 'shared' işaretçileri kullanarak birbirine referans verirse, hiçbir zaman silinmezler. İşaretçi türü (zayıf veya paylaşımlı) çalışma zamanında değiştirilmesi gerekiyorsa, [System::SmartPtr<T>::set_Mode()](./set_mode/) metodunu veya [System::DynamicWeakPtr](../dynamicweakptr/) sınıfını kullanın. [SmartPtr](./) sınıfı hiçbir sanal metoda sahip değildir. Bunu yalnızca kendi bellek yönetimi stratejinizi oluşturuyorsanız miras almanız gerekir. Bu tür, diğer nesnenin silinmesini yönetmek için bir işaretçidir. Yığın yerine yığıt (stack) üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da const referansla geçirilmelidir.

```cpp
template<class T>class SmartPtr
```


| Parametre | Açıklama |
| --- | --- |
| T | İşaret edilen nesnenin tipi. Ya [System::Object](../object/) olmalı ya da onun bir alt sınıfı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [begin](./begin/)() | Alt koleksiyonun [begin()](./begin/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [begin()](./begin/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [begin](./begin/)() const | Alt koleksiyonun [begin()](./begin/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [begin()](./begin/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [Cast](./cast/)() const | İşaretçiyi kendi tipine dönüştürür. |
| [Cast](./cast/)() const | İşaretçiyi static_cast kullanarak temel tipe dönüştürür. |
| [Cast](./cast/)() const | İşaretçiyi dynamic_cast kullanarak türetilmiş tipe dönüştürür. |
| [Cast](./cast/)() const | İşaretçiyi dynamic_cast kullanarak türetilmiş tipe dönüştürür. |
| [cbegin](./cbegin/)() const | Alt koleksiyonun [cbegin()](./cbegin/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [cbegin()](./cbegin/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [cend](./cend/)() const | Alt koleksiyonun [cend()](./cend/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [cend()](./cend/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [const_pointer_cast](./const_pointer_cast/)() const | İşaret edilen nesne üzerinde const_cast kullanarak işaretçiyi farklı bir tipe dönüştürür. |
| [dynamic_pointer_cast](./dynamic_pointer_cast/)() const | İşaret edilen nesne üzerinde dynamic_cast kullanarak işaretçiyi farklı bir tipe dönüştürür. |
| [end](./end/)() | Alt koleksiyonun [end()](./end/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [end()](./end/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [end](./end/)() const | Alt koleksiyonun [end()](./end/) metoduna erişim sağlayıcı. Yalnızca [SmartPtr_](./smartptr_/) [end()](./end/) metoduna sahip bir özelleştirme türü ise derlenir. |
| [get](./get/)() const | İşaret edilen nesneyi alır. |
| [get_Mode](./get_mode/)() const | İşaretçi modunu alır. |
| [get_shared](./get_shared/)() const | İşaret edilen nesneyi alır, ancak işaretçinin paylaşımlı modda olduğunu doğrular. |
| [get_shared_count](./get_shared_count/)() const | Referans verilen nesneye mevcut olan paylaşımlı işaretçi sayısını, mevcut işaretçi dahil olmak üzere alır. Mevcut işaretçinin paylaşımlı modda olduğunu doğrular. |
| [GetHashCode](./gethashcode/)() const | İşaret edilen nesne üzerinde [GetHashCode()](./gethashcode/) metodunu çağırır. |
| [GetObjectNotNull](./getobjectnotnull/)() const | Şu anda referans verilen nesneyi (varsa) alır veya bir istisna fırlatır. |
| [GetObjectOrNull](./getobjectornull/)() const | İşaret edilen nesneyi (varsa) alır veya nullptr döndürür. [get()](./get/) ile aynı. |
| [GetObjectOwner](./getobjectowner/)() const | Referans verilen nesneyi alır. |
| [GetPointer](./getpointer/)() const | İşaret edilen nesneyi (varsa) alır veya nullptr döndürür. [get()](./get/) ile aynı. |
| [Is](./is/)(const System::TypeInfo\&) const | İşaret edilen nesnenin belirli bir tipte ya da onun alt tipinde olup olmadığını kontrol eder. C# 'is' semantiğini izler. |
| [IsAliasingPtr](./isaliasingptr/)() const | İşaretçinin, sahip olduğu nesne (aliasing yapıcı ile oluşturulan) dışında başka bir nesneye işaret edip etmediğini kontrol eder. |
| [IsShared](./isshared/)() const | İşaretçinin paylaşımlı modda olup olmadığını kontrol eder. |
| [IsWeak](./isweak/)() const | İşaretçinin zayıf modda olup olmadığını kontrol eder. |
| explicit [operator bool](./operatorbool/)() const | İşaretçinin null olmadığını kontrol eder. |
| [operator!](./operator!/)() const | İşaretçinin null olup olmadığını kontrol eder. |
| [operator*](./operator_/)() const | İşaret edilen nesneye referans alır. İşaretçinin null olmadığını doğrular. |
| [operator->](./operator-_/)() const | Referans verilen nesnenin üyelerine erişim sağlar. |
| [operator<](./operator_/)(Y *) const | [SmartPtr](./) sınıfı için daha az karşılaştırma semantiği sağlar. |
| [operator<](./operator_/)(SmartPtr\<Y\> const\&) const | [SmartPtr](./) sınıfı için daha az karşılaştırma semantiği sağlar. |
| [operator=](./operator=/)(SmartPtr_\&&) | [SmartPtr](./) nesnesine taşıma ataması yapar. x kullanılmaz hâle gelir. |
| [operator=](./operator=/)(const SmartPtr_\&) | [SmartPtr](./) nesnesine kopya ataması yapar. |
| [operator=](./operator=/)(const SmartPtr\<Q\>\&) | [SmartPtr](./) nesnesine kopya ataması yapar. Gerekli tip dönüşümlerini gerçekleştirir. |
| [operator=](./operator=/)(Pointee_ *) | Ham işaretçiyi [SmartPtr](./) nesnesine atar. |
| [operator=](./operator=/)(std::nullptr_t) | İşaretçi değerini nullptr olarak ayarlar. |
| [operator==](./operator==/)(std::nullptr_t) const | İşaretçinin nullptr'ı işaret edip etmediğini kontrol eder. |
| [operator[]](./operator[]/)(IdxType) const | Dizi elemanları için erişimci. Yalnızca [SmartPtr_](./smartptr_/) [System::Array](../array/) özelleştirmesi ise derlenir. |
| [RemoveAliasing](./removealiasing/)() const | İşaretçiden aliasing'i (aliasing yapıcı tarafından oluşturulan) kaldırır, işaret ettiği aynı nesneyi (paylaşılıyorsa yönetir) ya da (zayıfsa izler) emin olur. |
| [reset](./reset/)(Pointee_ *) | İşaret edilen nesneyi ayarlar. |
| [reset](./reset/)() | İşaretçiyi nullptr'ı işaret edecek şekilde yapar. |
| [set_Mode](./set_mode/)(SmartPtrMode) | İşaretçi modunu ayarlar. Referans verilen nesnenin referans sayılarını değiştirebilir. |
| [SetContainedTemplateWeakPtr](./setcontainedtemplateweakptr/)(uint32_t) const | İşaret edilen nesnede (varsa) SetTemplateWeakPtr() metodunu çağırır. |
| [SmartPtr](./smartptr/)(SmartPtrMode) | Gerekli modda [SmartPtr](./) nesnesi oluşturur. |
| [SmartPtr](./smartptr/)(std::nullptr_t, SmartPtrMode) | Gerekli modda null-pointer [SmartPtr](./) nesnesi oluşturur. |
| [SmartPtr](./smartptr/)(Pointee_ *, SmartPtrMode) | Belirtilen nesneyi işaret eden [SmartPtr](./) oluşturur veya ham işaretçiyi [SmartPtr](./) tipine dönüştürür. |
| [SmartPtr](./smartptr/)(const SmartPtr_\&, SmartPtrMode) | [SmartPtr](./) nesnesini kopya yapıcı ile oluşturur. Her iki işaretçi de sonrasında aynı nesneyi işaret eder. |
| [SmartPtr](./smartptr/)(const SmartPtr\<Q\>\&, SmartPtrMode) | [SmartPtr](./) nesnesini kopya yapıcı ile oluşturur. Her iki işaretçi de sonrasında aynı nesneyi işaret eder. İzin verildiğinde tip dönüşümü yapar. |
| [SmartPtr](./smartptr/)(SmartPtr_\&&, SmartPtrMode) | [SmartPtr](./) nesnesini taşıma yapıcı ile oluşturur. Etkili olarak, iki işaretçi aynı moddaysa yer değiştirir. Çağrı sonrası x kullanılmaz hâle gelebilir. |
| explicit [SmartPtr](./smartptr/)(const Y\&) | Boş dizi başlatır. Bazı C# kod yapılarının çevrilmesinde kullanılır. |
| [SmartPtr](./smartptr/)(const SmartPtr\<P\>\&, Pointee_ *, SmartPtrMode) | [SmartPtr](./) oluşturur; bu, ptr'nin ilk değeriyle sahiplik bilgisini paylaşır, ancak alakasız ve yönetilmeyen p işaretçisini tutar. |
| [static_pointer_cast](./static_pointer_cast/)() const | İşaret edilen nesne üzerinde static_cast kullanarak işaretçiyi farklı bir tipe dönüştürür. |
| [ToObjectPtr](./toobjectptr/)() const | Herhangi bir işaretçi tipini [Object](../object/) işaretçisine dönüştürür. [Pointee_](./pointee_/) tipinin tam olmasını gerektirmez. |
| static [Type](./type/)() | Kısayol, [System::TypeInfo](../typeinfo/) nesnesini [Pointee_](./pointee_/) türü için elde etmeyi sağlar. |
| [~SmartPtr](./~smartptr/)() | [SmartPtr](./) nesnesini yok eder. Gerekirse, işaret edilen nesnenin referans sayacını azaltır ve nesneyi siler. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [ArrayType](./arraytype/) | [Pointee_](./pointee_/)'e eşittir, eğer [System::Array](../array/) bir özelleştirme ise, aksi takdirde void döner. |
| [Pointee_](./pointee_/) | İşaret edilen tip. |
| [SmartPtr_](./smartptr_/) | Özelleştirilmiş akıllı gösterici tipi. |
| [ValueType](./valuetype/) | İşaret edilen dizinin depolama tipi. Yalnızca T, [System::Array](../array/) bir özelleştirme ise anlamlıdır. |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
