---
title: "System::IComparable sınıfı"
linktitle: "IComparable"
second_title: "Aspose.Font C++ için"
description: "System::IComparable sınıfı. İki nesneyi karşılaştıran bir yöntem tanımlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 3600
url: /tr/cpp/system/icomparable/
---
## IComparable class


İki nesneyi karşılaştıran bir yöntem tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
template<typename T>class IComparable : public virtual System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Geçerli nesnenin karşılaştırıldığı nesnelerin türü |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [CompareTo](./compareto/)(T) | Geçerli nesneyi belirtilen nesneyle karşılaştırır. |

## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
