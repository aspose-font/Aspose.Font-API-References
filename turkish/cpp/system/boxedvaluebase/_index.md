---
title: "System::BoxedValueBase sınıfı"
linktitle: "BoxedValueBase"
second_title: "Aspose.Font C++ için"
description: "System::BoxedValueBase sınıfı. Kutulanmış bir değeri temsil eden türetilmiş sınıfın arayüzünü tanımlayan ve bazı temel yöntemleri uygulayan bir temel sınıftır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate edilmelidir. Bu tür bir örnek asla yığına (stack) ya da new operatörüyle oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 1100
url: /tr/cpp/system/boxedvaluebase/
---
## BoxedValueBase class


Kutulanmış bir değeri temsil eden bir türev sınıfının arayüzünü tanımlayan ve bazı temel yöntemlerini uygulayan bir temel sınıf. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığına (stack) veya new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisiyle sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class BoxedValueBase : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [GetTypeCode](./gettypecode/)() const | Geçerli nesne tarafından temsil edilen kutulanmış değerin türünü temsil eden değeri döndürür. |
| virtual [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const | Geçerli nesne tarafından temsil edilen kutulanmış değeri 64-bit tam sayı değerine dönüştürür. |
| virtual [IsBoxedEnum](./isboxedenum/)() | Geçerli nesnenin enum türünde bir kutulanmış değeri temsil edip etmediğini belirler. |
| static [Parse](./parse/)(const TypeInfo\&, const String\&, bool) | Belirtilen adla belirtilen enum'un sabit değerini kutular. Bir parametre, enum sabitinin adını belirten dize yorumlanırken büyük/küçük harf duyarlılığının göz ardı edilip edilmeyeceğini belirtir. |
| static [Parse](./parse/)(const TypeInfo\&, const String\&) | Belirtilen enum'un belirtilen adındaki sabit değerini kutular. |
| [ToString](./tostring/)(const System::String\&) const | Kutulanmış nesneyi belirtilen biçim dizesi kullanarak dizeye dönüştürür. |
| virtual [ToString](./tostring/)() const | C# [Object.ToString()](../object/tostring/) metodunun benzeri. Özel nesnelerin dizeye dönüştürülmesini sağlar. |
## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
