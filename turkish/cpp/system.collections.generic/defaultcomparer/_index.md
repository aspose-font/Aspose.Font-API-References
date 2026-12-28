---
title: "System::Collections::Generic::DefaultComparer sınıfı"
linktitle: "DefaultComparer"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::DefaultComparer sınıfı. Varsayılan karşılaştırıcı sınıfı. Değerleri karşılaştırmak için < operatörü ve == operatörünü kullanır. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığına (stack) ya da operator new ile oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman C++'da System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin."
type: docs
weight: 1000
url: /tr/cpp/system.collections.generic/defaultcomparer/
---
## DefaultComparer class


Varsayılan karşılaştırıcı sınıfı. Değerleri karşılaştırmak için < operatörü ve == operatörünü kullanır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığına (stack) ya da operator new ile oluşturulmamalıdır, aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
template<class T,typename>class DefaultComparer : public System::Collections::Generic::IComparer<T>
```


| Parametre | Açıklama |
| --- | --- |
| T | Karşılaştırılan tip. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Compare](./compare/)(typename ThisType::args_type, typename ThisType::args_type) const override | RTTI bilgisi. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [BaseType](./basetype/) | Uygulanan arayüz. |
| [ThisType](./thistype/) | Geçerli tip. |

## Ayrıca Bakınız

* Class [IComparer](../icomparer/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
