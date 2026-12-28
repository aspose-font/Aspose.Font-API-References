---
title: "System::ReadOnlyMemory sınıfı"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font C++ için"
description: "System::ReadOnlyMemory sınıfı. Bir dizi tarafından desteklenen yalnızca okunabilir bir bellek segmentini temsil eder C++'ta."
type: docs
weight: 6000
url: /tr/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Bir dizi tarafından desteklenen yalnızca okunabilir bir bellek segmentini temsil eder.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [get_Empty](./get_empty/)() | Boş bir [ReadOnlyMemory](./) örneği alır. |
| [get_Span](./get_span/)() const | Geçerli belleği temsil eden yalnızca okunabilir bir aralığı alır. |
| [Slice](./slice/)(int32_t, int32_t) const | Geçerli yalnızca okunabilir belleğin bir dilimini oluşturur. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Belirtilen diziden bir [ReadOnlyMemory](./) örneği oluşturur. |
| [ToString](./tostring/)() const | Karakter yalnızca okunabilir belleği bir dize temsiline dönüştürür. |
| [ToString](./tostring/)() const | Normal yalnızca okunabilir belleği bir dize temsiline dönüştürür. |
## Açıklamalar


Dizi bölgesi üzerinde yalnızca okunabilir bir aralık sunar ve dilimlemeyi destekler.
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
