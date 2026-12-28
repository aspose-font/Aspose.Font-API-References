---
title: "System::Buffers::ArrayBufferWriter sınıfı"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayBufferWriter sınıfı. C++'ta verilerin yazılabileceği yığın tabanlı, dizi destekli bir çıkış havuzunu temsil eder."
type: docs
weight: 100
url: /tr/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Verilerin yazılabileceği yığın tabanlı, dizi destekli bir çıktı alıcısını temsil eder.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Parametre | Açıklama |
| --- | --- |
| T | Yazıcının tuttuğu öğelerin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Yazıcıya **count** miktarında verinin çıkış Span/Memory'ye yazıldığını bildirir. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Varsayılan başlangıç kapasitesiyle, verilerin yazılabileceği bir [ArrayBufferWriter](./) örneği oluşturur. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Belirtilen bir başlangıç kapasitesiyle, verilerin yazılabileceği bir [ArrayBufferWriter](./) örneği oluşturur. |
| [Clear](./clear/)() | Alt tamponda yazılan verileri temizler. |
| [get_Capacity](./get_capacity/)() const | Temel tampon içinde toplam alan miktarını döndürür. |
| [get_FreeCapacity](./get_freecapacity/)() const | Temel tamponun büyümesini zorlamadan hâlâ yazılabilecek mevcut alan miktarını döndürür. |
| [get_WrittenCount](./get_writtencount/)() const | Şu ana kadar temel tamponda yazılan veri miktarını döndürür. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Şu ana kadar temel tamponda yazılan veriyi bir [ReadOnlyMemory](../../system/readonlymemory/) olarak döndürür. |
| [get_WrittenSpan](./get_writtenspan/)() const | Şu ana kadar temel tamponda yazılan veriyi bir [ReadOnlySpan](../../system/readonlyspan/) olarak döndürür. |
| [GetMemory](./getmemory/)(int32_t) override | İstenen uzunluğa (**sizeHint** ile belirtilen) en az kadar bir [Memory](../../system/memory/) döndürür. **sizeHint** sağlanmazsa (veya 0 ise), boş olmayan bir tampon döndürülür. |
| [GetSpan](./getspan/)(int32_t) override | İstenen uzunluğa (**sizeHint** ile belirtilen) en az kadar bir [Span](../../system/span/) döndürür. **sizeHint** sağlanmazsa (veya 0 ise), boş olmayan bir tampon döndürülür. |
| [ResetWrittenCount](./resetwrittencount/)() | Temel tamponda yazılan veriyi içeriğini sıfırlamadan sıfırlar. |

## Ayrıca Bakınız

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
