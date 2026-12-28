---
title: "System::Attribute sınıfı"
linktitle: "Özellik"
second_title: "Aspose.Font C++ için"
description: "System::Attribute sınıfı. Özel nitelikler için temel sınıf. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirmek için kullanın."
type: docs
weight: 600
url: /tr/cpp/system/attribute/
---
## Attribute class


Özel nitelikler için temel sınıf. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) ya da new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi işlevlere argüman olarak geçirmek için kullanın.

```cpp
class Attribute : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&, const TypeInfo\&) | Belirtilen türe uygulanmış belirli bir tipteki özel niteliği döndürür. |
| static [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&) | Belirtilen türe uygulanmış tüm özel nitelikleri döndürür. |
## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
