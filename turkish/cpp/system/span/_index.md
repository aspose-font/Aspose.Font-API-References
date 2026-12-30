---
title: "System::Span sınıfı"
linktitle: "Span"
second_title: "Aspose.Font C++ için"
description: "System::Span sınıfı. C++'ta C++20'nin std::span'ına benzer şekilde, rastgele belleğin kesintisiz bir bölgesini temsil eder."
type: docs
weight: 6600
url: /tr/cpp/system/span/
---
## Span class


Arbitrary (keyfi) belleğin kesintisiz bir bölgesini temsil eder; C++20'nin std::span'ına benzer.

```cpp
template<typename T>class Span : public System::Details::SpanCore<T, Span<T>, Span<T>>
```


| Parametre | Açıklama |
| --- | --- |
| T | Span içindeki öğelerin tipi. Bu sınıf, nesnelerin kesintisiz dizileriyle tip güvenli bir şekilde çalışmayı sağlar. Dizileri, yığın dizilerini veya ham işaretçileri, sınır kontrolünü koruyarak sarmak için kullanılabilir. [Span](./) işaret ettiği belleği sahiplenmez - sadece mevcut belleğe bir görünüm sunar. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Clear](./clear/)() const | Tüm öğeleri varsayılan değere ayarlayarak span'in içeriğini temizler. |
| [Fill](./fill/)(const T\&) const | Span'i belirtilen değerle doldurur. |
| static [to_Span](./to_span/)(const typename BaseType::ArrayPtrT\&) | Bir diziyi [Span](./) tipine dönüştürür. |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
