---
title: "System::Collections::Generic::SimpleEnumerator sınıfı"
linktitle: "SimpleEnumerator"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::SimpleEnumerator sınıfı. Basit kapsayıcıların öğelerini doğrudan rbegin() ve rend() işlevlerini kullanarak tutan yineleyici sınıfı. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirmek için kullanın."
type: docs
weight: 4400
url: /tr/cpp/system.collections.generic/simpleenumerator/
---
## SimpleEnumerator class


Basit kapsayıcıların öğelerini doğrudan rbegin() ve rend() işlevlerini kullanarak tutan yineleyici sınıfı. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi işlevlere argüman olarak geçirmek için kullanın.

```cpp
template<typename Container,typename Element>class SimpleEnumerator : public System::Collections::Generic::BaseEnumerator<Container, typename Container::value_type>
```


| Parametre | Açıklama |
| --- | --- |
| Kapsayıcı | İterasyon yapılacak kapsayıcı türü. |
| Öğe | Öğe türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [CloneIterator](./cloneiterator/)() const override | Geçerli yineleyiciyi klonlar. |
| [get_Current](./get_current/)() const override | 'current' öğesini alır. |
| [SimpleEnumerator](./simpleenumerator/)(Object::ptr, Container\&) | Basit bir yineleyici oluşturur. |

## Ayrıca Bakınız

* Class [BaseEnumerator](../baseenumerator/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
