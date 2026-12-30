---
title: "System::Runtime::InteropServices::MemoryMarshal sınıfı"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::MemoryMarshal sınıfı. Bellek marshalling uygulamasını sağlar. Yalnızca çevrilen kodla uyumluluk amacıyla, C++ tarafında yönetilen kod desteklenmediği için. Bu, örnek hizmetleri olmayan statik bir türdür. C++'ta hiçbir şekilde onun örneklerini oluşturmayınız."
type: docs
weight: 200
url: /tr/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Bellek marshalling uygulaması sağlar. Yalnızca çevrilen kodla uyumluluk için, C++ tarafında yönetilen kod desteklenmediği için. Bu, örnek hizmeti olmayan statik bir türdür. Herhangi bir şekilde onun örneklerini asla oluşturmayın.

```cpp
class MemoryMarshal
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Bir birincil tip T'nin [Span](../../system/span/)ını baytların [Span](../../system/span/)ına dönüştürür. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | [ReadOnlyMemory](../../system/readonlymemory/)ı değiştirilebilir [Memory](../../system/memory/)a dönüştürür. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Bir birincil tip TFrom'ın [Span](../../system/span/)ını başka bir birincil tip TTo'nun [Span](../../system/span/)ına dönüştürür. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Belirtilen span'ın ilk öğesine bir referans alır. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Belirtilen yalnızca-okunur span'ın ilk öğesine bir referans alır. |
## Ayrıca Bakınız

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
