---
title: "System::ObjectExt sınıfı"
linktitle: "ObjectExt"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt sınıfı. Nesne olmayan C++ tipleri (dizeler, sayılar, vb.) için çağrılan C# Object metodlarını taklit eden statik yöntemler sağlar. Bu, örnek hizmeti olmayan statik bir tiptir. C++'ta hiçbir şekilde onun örneklerini oluşturmayınız."
type: docs
weight: 5500
url: /tr/cpp/system/objectext/
---
## ObjectExt class


Nesne olmayan C++ tipleri (dizeler, sayılar, vb.) için çağrılan C# [Object](../object/) metodlarını taklit eden statik yöntemler sağlar. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayınız.

```cpp
class ObjectExt : public System::ObjectType
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [ArrayInitializerCast](./arrayinitializercast/)(From ...) | Dizi temel değerlerini dönüştürür (C# bunu otomatik yapar ancak C++ muhtemelen yapmaz). |
| static [Box](./box/)(const T\&) | Değer tiplerini [Object](../object/) tipine dönüştürmek için kutular. Enum tipleri için uygulama. |
| static [Box](./box/)(const T\&) | Değer tiplerini [Object](../object/) tipine dönüştürmek için kutular. Enum olmayan tipler için uygulama. |
| static [Box](./box/)(const T\&) | [Nullable](../nullable/) tiplerini [Object](../object/) tipine dönüştürmek için kutular. |
| static [Box](./box/)(const String\&) | Dize değerlerini kutular. |
| static [BoxEnum](./boxenum/)(T) | Enum tiplerini [Object](../object/) olarak yaymak için kutular. |
| static [CastToIList](./casttoilist/)(const SmartPtr\<Object\>\&) |  |
| static [Coalesce](./coalesce/)(T0, T1) | Null olmayan tipler için '??' operatörünün çevirisinin uygulanması. |
| static [Coalesce](./coalesce/)(System::Nullable\<T0\>, T1) | Nullable tipler için '??' operatörünün çevirisinin uygulanması. |
| static [CoalesceAssign](./coalesceassign/)(T0\&, T1) | '??=' operatörünün çevirisinin uygulanması. |
| static [CoalesceInternal](./coalesceinternal/)(RT1, F) | Null olmayan tipler için '??' operatörünün çevirisinin uygulanması. RT2'nin RT1'e dönüştürülebileceği durum için aşırı yükleme. |
| static [CoalesceVoid](./coalescevoid/)(T0, T1) | Sağ kısmın void döndürdüğü (örneğin bir istisna fırlattığı) durumlar için '??' operatörünün uygulanması. |
| static [Equals](./equals/)(const T\&, const T2\&) |  |
| static [Equals](./equals/)(const T\&, const T2\&) | C++'ta herhangi bir tip için çalışan C# [Object.Equals](../object/equals/) çağrıları için ikame. Akıllı işaretçi tipleri için aşırı yükleme. |
| static [Equals](./equals/)(T, const T2\&) | C++'ta herhangi bir tip için çalışan C# [Object.Equals](../object/equals/) çağrıları için ikame. Yapı tipleri için aşırı yükleme. |
| static [Equals](./equals/)(const T\&, const T2\&) | C++'ta herhangi bir tip için çalışan C# [Object.Equals](../object/equals/) çağrıları için ikame. Skaler tipler için aşırı yükleme. |
| static [Equals](./equals/)(const char_t(&), String) | C++'ta herhangi bir tip için çalışan C# [Object.Equals](../object/equals/) çağrıları için ikame. Dize karşılaştırmasıyla dize sabiti için aşırı yükleme. |
| static [Equals](./equals/)(const System::String\&, const System::String\&) | [System.String](../string/) için [Object.Equals](../object/equals/). |
| static [Equals](./equals/)(const float\&, const float\&) | IEC 60559:1989'a göre NaN'in herhangi bir değere, NaN dahil, eşit olmamasına rağmen, iki NaN'in eşit kabul edildiği C# tarzı kayan nokta karşılaştırmasını taklit eder. |
| static [Equals](./equals/)(const double\&, const double\&) | IEC 60559:1989'a göre NaN'in herhangi bir değere, NaN dahil, eşit olmamasına rağmen, iki NaN'in eşit kabul edildiği C# tarzı kayan nokta karşılaştırmasını taklit eder. |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [GetHashCode](./gethashcode/)(const T\&) | [GetHashCode()](./gethashcode/) çağrılarını uygular; hem [Object](../object/) alt sınıflarında hem de ilgisiz tiplerde çalışır. |
| static [Is](./is/)(const T\&) | 'is' operatörünün çevirisini uygular. Kutulanabilir (değer) tipler için özelleştirme, ki bunlar tam olarak budur. |
| static [Is](./is/)(const U\&) | 'is' operatörünün çevirisini uygular. 'final' sınıflar için optimize edilmiş işaretçi tipleri için özelleştirme. |
| static [Is](./is/)(const U\&) | 'is' operatörünün çevirisini uygular. İşaretçi tipleri için özelleştirme. |
| static [Is](./is/)(const Object\&) | 'is' operatörünün çevirisini uygular. Değer tipleri için özelleştirme. |
| static [Is](./is/)(const Object\&) | 'is' operatörünün çevirisini uygular. Dönüştürülemez tipler için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | 'is' operatörünün çevirisini uygular. İşaretçi tipleri için özelleştirme. |
| static [Is](./is/)(const ExceptionWrapper\<U\>\&) | 'is' operatörünün çevirisini uygular. İstisna sarmalayıcı tipleri için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | 'is' operatörünün çevirisini uygular. Nullable tipler için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | 'is' operatörünün çevirisini uygular. == operatörü tanımlı kutulanabilir tipler için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | 'is' operatörünün çevirisini uygular. == operatörü tanımlanmamış kutulanabilir tipler için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<V\>\&) | 'is' operatörünün çevirisini uygular. Arayüzlere kutulanmış değer tipleri için özelleştirme. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | ‘is’ operatörünün çevirisini uygular. Enum tipleri için özelleştirme. |
| static [Is](./is/)(const WeakPtr\<U\>\&) | ‘is’ operatörünün çevirisini uygular. Enum tipleri ve zayıf işaretçiler için özelleştirme. |
| static [Is](./is/)(const Nullable\<U\>\&) | ‘is’ operatörünün çevirisini uygular. [Nullable](../nullable/) tipi için özelleştirme. |
| static [Is](./is/)(const char16_t *) | ‘is’ operatörünün çevirisini uygular. Dize sabiti için özelleştirme. |
| static [Is](./is/)(int32_t) | ‘is’ operatörünün çevirisini uygular. Tam sayı sabiti için özelleştirme. |
| static [IsBoxedValue](./isboxedvalue/)(const SmartPtr\<Object\>\&) | Nesnenin kutulanmış bir değer olup olmadığını denetler. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | [Object](../object/) nesnesini bilinmeyen türe dönüştürür, hem akıllı işaretçi türünü hem de kutulanmış değer durumlarını ele alır. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | [Object](../object/) nesnesini bilinmeyen türe dönüştürür, hem akıllı işaretçi türünü hem de kutulanmış değer durumlarını ele alır. |
| static [ToString](./tostring/)(const char_t *) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(const Nullable\<T\>\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(const T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(const T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(T\&&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(const T\&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [ToString](./tostring/)(T\&&) | C# ToString metodunun herhangi bir C++ türünde çalışması için ikame. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | [Object](../object/) tipine dönüştürdükten sonra değer tiplerini kutudan çıkarır. Enum tipleri için uygulama. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | [Object](../object/) tipine dönüştürdükten sonra değer tiplerini kutudan çıkarır. Enum olmayan ve nullable olmayan tipler için uygulama. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | [Object](../object/) tipine dönüştürdükten sonra değer tiplerini kutudan çıkarır. Enum olmayan ve nullable olmayan tipler için uygulama. |
| static [Unbox](./unbox/)(E) | Enum tiplerini tam sayıya kutudan çıkarır. |
| static [Unbox](./unbox/)(E) | Enum tiplerini dönüştürür. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Dize değerlerini kutudan çıkarır. |
| static [UnboxStringSafe](./unboxstringsafe/)(const SmartPtr\<Object\>\&) | Kutulanmış değerden dizeyi kutudan çıkarır. |
| static [UnboxToNullable](./unboxtonullable/)(const SmartPtr\<Object\>\&, bool) | Nesneyi nullable tipe kutudan çıkarır. |
| static [UnknownIsNull](./unknownisnull/)(T) | Bilinmeyen tip nesnesinin nullptr olup olmadığını denetler. Skaler olmayan tipler için aşırı yükleme. |
| static [UnknownIsNull](./unknownisnull/)(T) | Bilinmeyen tip nesnesinin nullptr olup olmadığını denetler. Skaler tipler için aşırı yükleme. |
| static [UnknownToObject](./unknowntoobject/)(T) | Bilinmeyen tipi [Object](../object/) tipine dönüştürür, hem akıllı işaretçi türünü hem de değer türü durumlarını ele alır. |
| static [UnknownToObject](./unknowntoobject/)(const T\&) | Bilinmeyen tipi [Object](../object/) tipine dönüştürür, hem akıllı işaretçi türünü hem de değer türü durumlarını ele alır. |
## Ayrıca Bakınız

* Class [ObjectType](../objecttype/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
