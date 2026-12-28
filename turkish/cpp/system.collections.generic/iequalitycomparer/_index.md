---
title: "System::Collections::Generic::IEqualityComparer sınıfı"
linktitle: "IEqualityComparer"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEqualityComparer sınıfı. İki nesneyi eşitlik açısından karşılaştırma imkanı sağlayan bir arayüz. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin bir örneğini yığına (stack) veya new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirin."
type: docs
weight: 2500
url: /tr/cpp/system.collections.generic/iequalitycomparer/
---
## IEqualityComparer class


Eşitlik açısından iki nesneyi karşılaştırma imkanı sağlayan bir arayüz. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin bir örneğini yığına (stack) veya new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi işlevlere argüman olarak geçirin.

```cpp
template<typename T>class IEqualityComparer : public virtual System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Karşılaştırılan tip. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Equals](./equals/)(T, T) const | RTTI bilgisi. |
| virtual [GetHashCode](./gethashcode/)(T) const | Bir nesne için hash kodunu alır. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
