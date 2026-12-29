---
title: "System::Memory sınıfı"
linktitle: "Memory"
second_title: "Aspose.Font C++ için"
description: "System::Memory sınıfı. C++'ta bir dizi tarafından desteklenen değiştirilebilir bir bellek segmentini temsil eder."
type: docs
weight: 5000
url: /tr/cpp/system/memory/
---
## Memory class


Bir dizi tarafından desteklenen değiştirilebilir bir bellek segmentini temsil eder.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Bu belleğin içeriğini hedef bellek içine kopyalar. |
| static [get_Empty](./get_empty/)() | Boş bir [Memory](./) örneği alır. |
| [get_Span](./get_span/)() const | Geçerli belleği temsil eden bir span alır. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | [Memory](./) nesnesini [ReadOnlyMemory](../readonlymemory/) nesnesine örtülü olarak dönüştürür. |
| [Slice](./slice/)(int32_t, int32_t) const | Geçerli belleğin bir dilimini oluşturur. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Belirtilen diziden bir [Memory](./) örneği oluşturur. |
| [ToString](./tostring/)() const | Karakter belleğini bir dize temsiline dönüştürür. |
| [ToString](./tostring/)() const | Normal belleği bir dize temsiline dönüştürür. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Bu belleğin içeriğini hedef belleğe kopyalamaya çalışır. |
## Açıklamalar


Dizi bölgesi üzerinde bir span ortaya çıkarır ve dilimleme ile kopyalamayı destekler.
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
