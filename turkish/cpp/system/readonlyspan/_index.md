---
title: "System::ReadOnlySpan sınıfı"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font C++ için"
description: "System::ReadOnlySpan sınıfı. C++'ta Span sınıfı içinde kullanılmak üzere yönlendirilir."
type: docs
weight: 6100
url: /tr/cpp/system/readonlyspan/
---
## ReadOnlySpan class


[Span](../span/) sınıfı içinde kullanılmak üzere yönlendirilir.

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Parametre | Açıklama |
| --- | --- |
| T | Span içindeki öğelerin türü. Bu sınıf, nesnelerin ardışık dizileriyle yalnızca okuma amaçlı, tip güvenli bir şekilde çalışmayı sağlar. Dizileri, yığın dizilerini veya ham işaretçileri, sınır denetimini koruyarak sarmak için kullanılabilir. [ReadOnlySpan](./) işaret ettiği belleği sahiplenmez - yalnızca mevcut belleğe bir görünüm sunar. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Boş bir yalnızca okuma span'ı oluşturur. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Normal bir span'dan yalnızca okuma span'ı oluşturur. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Bir dize sabitinden yalnızca okuma span'ı oluşturur. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Bir diziyi [ReadOnlySpan](./) tipine dönüştürür. |
## Açıklamalar


Keyfi bir belleğin yalnızca okuma amaçlı ardışık bölgesini temsil eder.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
