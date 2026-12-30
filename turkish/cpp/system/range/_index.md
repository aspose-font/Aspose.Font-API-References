---
title: "System::Range sınıfı"
linktitle: "Aralık"
second_title: "Aspose.Font C++ için"
description: "System::Range sınıfı. Başlangıç ve bitiş indeksi olan bir aralığı temsil eder. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 5900
url: /tr/cpp/system/range/
---
## Range class


Başlangıç ve bitiş indeksi olan bir aralığı temsil eder. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
class Range : public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | Koleksiyonun başından başlayan ve belirtilen bitiş indeksinde sona eren bir aralık oluşturur. |
| [Equals](./equals/)(const Range\&) const | Geçerli aralığın belirtilen aralığa eşit olup olmadığını belirler. |
| static [get_All](./get_all/)() | Tüm koleksiyonu temsil eden bir [Range](./) döndürür. |
| [get_End](./get_end/)() const | End indeksini alır. |
| [get_Start](./get_start/)() const | Start indeksini alır. |
| [GetHashCode](./gethashcode/)() const | Geçerli aralık için bir karma kodu döndürür. |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | Belirtilen koleksiyon uzunluğu için sıfır tabanlı başlangıç ofseti ve uzunluğu hesaplar. |
| [Range](./range/)() | Boş bir aralık oluşturur. |
| [Range](./range/)(const Index\&, const Index\&) | Belirtilen başlangıç ve bitiş indekslerinden bir [Range](./) oluşturur. |
| static [StartAt](./startat/)(const Index\&) | Belirtilen başlangıç indeksinde başlayan ve koleksiyonun sonuna kadar uzanan bir aralık oluşturur. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
