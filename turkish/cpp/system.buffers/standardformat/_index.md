---
title: "System::Buffers::StandardFormat class"
linktitle: "StandardFormat"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::StandardFormat class. İsteğe bağlı bir hassasiyete sahip standart bir biçim belirteci temsil eder. Bir biçim simgesi (tek bir karakter, ör. ''D'', ''X'', ''O'' veya varsayılan biçim için ''\\\\0'') ve [0, 99] aralığında isteğe bağlı bir hassasiyet içerir. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 1000
url: /tr/cpp/system.buffers/standardformat/
---
## StandardFormat class


İsteğe bağlı bir hassasiyete sahip standart bir biçim belirteci temsil eder. Bir biçim simgesi (tek bir karakter, ör. 'D', 'X', 'O' veya varsayılan biçim için '\\0') ve [0, 99] aralığında isteğe bağlı bir hassasiyet içerir. Bu tür, yığına tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../../system/smartptr/) sınıfını asla kullanmayın.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Geçerli örneğin belirtilen örnek ile eşit olup olmadığını belirler. |
| [get_Format](./get_format/)() const | Standart biçim simgesini alır. |
| [get_IsDefault](./get_isdefault/)() const | Bu örneğin varsayılan biçimi temsil edip etmediğini belirler. |
| [get_Precision](./get_precision/)() const | Bu biçim için hassasiyeti (rakam sayısı) alır, yoksa NoPrecision döndürür. |
| [GetHashCode](./gethashcode/)() const | Geçerli [StandardFormat](./) için bir karma kodu döndürür. |
| [StandardFormat](./standardformat/)() | Varsayılan biçimi temsil eden bir varsayılan [StandardFormat](./) oluşturur. |
| explicit [StandardFormat](./standardformat/)(char_t) | Belirtilen biçim simgesi ve hassasiyetsiz bir [StandardFormat](./) oluşturur. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Belirtilen format sembolü ve hassasiyet ile bir [StandardFormat](./) oluşturur. |
| [ToString](./tostring/)() const | Mevcut [StandardFormat](./) nesnesinin dize temsilini döndürür. Varsayılan format örnekleri "default" olarak temsil edilir; aksi takdirde temsil, isteğe bağlı olarak hassasiyet eklenmiş format sembolüdür, ör. "X", "X4", "O". |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Varsayılan formatı temsil etmek için kullanılan sembol. Formatı bu değere eşit (ve Hassasiyeti NoPrecision olan) bir örnek varsayılan olarak kabul edilir. |
| static constexpr [NoPrecision](./noprecision/) | Belirlenebilecek en yüksek hassasiyet değeri. Bu değerde bir hassasiyet "no explicit precision" anlamına gelir. |
## Ayrıca Bakınız

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
