---
title: "System::StringComparer sınıfı"
linktitle: "StringComparer"
second_title: "Aspose.Font C++ için"
description: "System::StringComparer sınıfı. Dizeleri farklı karşılaştırma modlarıyla karşılaştırır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirin."
type: docs
weight: 6800
url: /tr/cpp/system/stringcomparer/
---
## StringComparer class


Dizeleri farklı karşılaştırma modlarıyla karşılaştırır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
class StringComparer : public virtual System::Object,
                       public System::Collections::Generic::IComparer<String>,
                       public System::Collections::Generic::IEqualityComparer<String>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Compare](./compare/)(args_type, args_type) const override | Mevcut ayarları kullanarak iki dizeyi karşılaştırır. |
| static [Create](./create/)(const System::SharedPtr\<System::Globalization::CultureInfo\>\&, bool) | Kültüre özgü karşılaştırıcı oluşturur. |
| [Equals](./equals/)(String, String) const override | Mevcut ayarları kullanarak iki dizenin eşit olup olmadığını denetler. |
| static [get_CurrentCulture](./get_currentculture/)() | Mevcut kültür karşılaştırıcı tek örnek. |
| static [get_CurrentCultureIgnoreCase](./get_currentcultureignorecase/)() | Mevcut kültür büyük/küçük harf duyarsız karşılaştırıcı tek örnek. |
| static [get_InvariantCulture](./get_invariantculture/)() | Değişmez kültür karşılaştırıcı tek örnek. |
| static [get_InvariantCultureIgnoreCase](./get_invariantcultureignorecase/)() | Değişmez kültür büyük/küçük harf duyarsız karşılaştırıcı tek örnek. |
| static [get_Ordinal](./get_ordinal/)() | Ordinal karşılaştırıcı tek örnek. |
| static [get_OrdinalIgnoreCase](./get_ordinalignorecase/)() | Ordinal büyük/küçük harf duyarsız karşılaştırıcı tek örnek. |
| [GetHashCode](./gethashcode/)(String) const override | Dizenin hash kodunu alır. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [args_type](./args_type/) | RTTI bilgisi. |
## Ayrıca Bakınız

* Class [Object](../object/)
* Class [IComparer](../../system.collections.generic/icomparer/)
* Class [IEqualityComparer](../../system.collections.generic/iequalitycomparer/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
