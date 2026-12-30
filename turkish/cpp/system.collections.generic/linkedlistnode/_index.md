---
title: "System::Collections::Generic::LinkedListNode sınıfı"
linktitle: "LinkedListNode"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::LinkedListNode sınıfı. Bağlı listenin düğümü. Bağlı listede sarılmış std::list yineleyicisi üzerine bir sarmalayıcı uygular. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin bir örneğini yığına (stack) veya new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta işlevlere argüman olarak geçirin."
type: docs
weight: 3600
url: /tr/cpp/system.collections.generic/linkedlistnode/
---
## LinkedListNode class


Bağlı listenin düğümü. Bağlı listede sarılmış std::list yineleyicisi üzerine bir sarmalayıcı uygular. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin bir örneğini yığına (stack) veya new operatörüyle oluşturmaktan kaçının, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi işlevlere argüman olarak geçirin.

```cpp
template<typename T>class LinkedListNode : public System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Depolanan değer tipi. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_List](./get_list/)() const | İçeren listeyi alır. |
| [get_Next](./get_next/)() const | Sonraki düğümü alır. |
| [get_Previous](./get_previous/)() const | Önceki düğümü alır. |
| [get_Value](./get_value/)() const | Depolanan değeri alır. |
| [LinkedListNode](./linkedlistnode/)(const T\&) | Yapıcı. |
| [set_Value](./set_value/)(const T\&) | Depolanan değeri ayarlar. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
