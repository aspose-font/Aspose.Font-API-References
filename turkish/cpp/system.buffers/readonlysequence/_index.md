---
title: "System::Buffers::ReadOnlySequence sınıfı"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ReadOnlySequence sınıfı. Elemanların bir sırasını temsil eder; bu sıra tek bir bitişik bellek bloğu ya da C++'ta bitişik bellek segmentlerinden oluşan bir bağlı liste tarafından sağlanabilir."
type: docs
weight: 700
url: /tr/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


Tek bir bitişik bellek bloğu ya da bitişik bellek segmentlerinden oluşan bir bağlı liste tarafından desteklenebilen bir öğe dizisini temsil eder.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| Parametre | Açıklama |
| --- | --- |
| T | Sıradaki elemanların tipi. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | Mevcut sıranın belirtilen sırayla aynı aralığı referans alıp almadığını belirler. |
| static [get_Empty](./get_empty/)() | Varsayılan (boş) [ReadOnlySequence](./) örneğini alır. |
| [get_End](./get_end/)() const | Sıradaki son elemanın bir sonrasındaki konumu alır. |
| [get_First](./get_first/)() const | Sıranın ilk bellek bloğunu alır. |
| [get_FirstSpan](./get_firstspan/)() const | Sıranın ilk bellek bloğunu yalnızca okunabilir bir span olarak alır. |
| [get_IsEmpty](./get_isempty/)() const | Sıranın boş olup olmadığını belirler. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | Sıranın tek bir bitişik bellek bloğundan oluşup oluşmadığını belirler. |
| [get_Length](./get_length/)() const | Sıradaki eleman sayısını alır. |
| [get_Start](./get_start/)() const | Sıradaki ilk elemanın konumunu alır. |
| [GetHashCode](./gethashcode/)() const | Mevcut sıra için bir karma kodu döndürür. |
| [GetPosition](./getposition/)(int64_t) const | Sıranın başlangıcından belirtilen sıfır tabanlı ofsete konumu alır. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | Verilen başlangıç konumundan belirtilen sıfır tabanlı ofsete konumu alır. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | Mevcut sıranın belirtilen sıradan farklı bir aralığı referans alıp almadığını belirler. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | Mevcut sıranın belirtilen sırayla aynı aralığı referans alıp almadığını belirler. |
| [ReadOnlySequence](./readonlysequence/)() | Boş bir [ReadOnlySequence](./) oluşturur. |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | Belirtilen bitişik belleği saran tek segmentli bir sıra oluşturur. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | Başlangıç ve bitiş konumlarıyla tanımlanan bir aralıktan çok segmentli bir sıra oluşturur. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | Segmentlerin bir bağlı listesinden çok segmentli bir sıra oluşturur. |
| [Slice](./slice/)(int64_t) const | Verilen ofsetten başlayan sıranın bir dilimini oluşturur. |
| [Slice](./slice/)(int64_t, int64_t) const | Başlangıç ve uzunlukla tanımlanan sıranın bir dilimini oluşturur. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | Başlangıç ve bitiş konumlarıyla tanımlanan sıranın bir dilimini oluşturur. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | Verilen konumu içeren bellek bloğunu alır. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static [Empty](./empty/) | Varsayılan (boş) [ReadOnlySequence](./) örneği. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [value_type](./value_type/) | Eleman türü. |

## Ayrıca Bakınız

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
