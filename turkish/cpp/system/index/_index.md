---
title: "System::Index sınıfı"
linktitle: "Index"
second_title: "Aspose.Font C++ için"
description: "System::Index sınıfı. Bir koleksiyonda bir dizini temsil eder. Dizin başlangıçtan ya da sondan olabilir. Bu tip yığıt (stack) üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu tipin nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 4300
url: /tr/cpp/system/index/
---
## Index class


Bir koleksiyonda bir dizini temsil eder. Dizin başlangıçtan ya da sondan olabilir. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
class Index : public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | Geçerli örnek ile belirtilen [Index](./) aynı konumu temsil edip etmediğini belirler. |
| static [FromEnd](./fromend/)(int32_t) | Koleksiyonun sonuna göre göreceli bir [Index](./) oluşturur. |
| static [get_End](./get_end/)() | Bir koleksiyonun sonunu temsil eden bir [Index](./) nesnesini alır. |
| [get_IsFromEnd](./get_isfromend/)() const | İndeksin sondan mı olduğunu gösteren bir değeri alır. |
| static [get_Start](./get_start/)() | Bir koleksiyonun başlangıcını temsil eden bir [Index](./) nesnesini alır. |
| [get_Value](./get_value/)() const | İndeks değerini alır. |
| [GetHashCode](./gethashcode/)() const | Geçerli indeks için bir karma kodu döndürür. |
| [GetOffset](./getoffset/)(int32_t) const | Geçerli [Index](./) değerini belirtilen uzunluktaki bir koleksiyonun başlangıcından ofsete dönüştürür. |
| [Index](./index/)() | Bir koleksiyonun başlangıcını temsil eden bir örnek oluşturur. |
| [Index](./index/)(int32_t) | Bir koleksiyonun başlangıcından belirtilen konumu temsil eden bir örnek oluşturur. |
| [Index](./index/)(int32_t, bool) | Belirtilen indeksi temsil eden bir örnek oluşturur. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
