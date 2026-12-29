---
title: "System::Buffers::IBufferWriter sınıfı"
linktitle: "IBufferWriter"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::IBufferWriter sınıfı. Veriler için bir alıcıyı temsil eder; bir tüketici bu alıcıya veri yazabilir. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak tahsis edilmelidir. Bu tür bir örneği yığıt üzerinde veya operator new kullanarak oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 400
url: /tr/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Veriler için bir alıcıyı temsil eder; bir tüketici bu alıcıya veri yazabilir. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örneği yığıt üzerinde veya operator new kullanarak oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Yazıcı tarafından tutulan öğenin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | [IBufferWriter](./) uygulamasını **count** öğenin çıktıya yazıldığını bildirir. |
| virtual [GetMemory](./getmemory/)(int32_t) | Yazılabilir bir [Memory](../../system/memory/) döndürür ve en az **sizeHint** öğeye sahip olduğu garanti edilir. |
| virtual [GetSpan](./getspan/)(int32_t) | Yazılabilir bir [Span](../../system/span/) döndürür ve en az **sizeHint** öğeye sahip olduğu garanti edilir. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
