---
title: "System::Buffers::ReadOnlySequenceSegment sınıfı"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ReadOnlySequenceSegment sınıfı. C++'ta çok segmentli bir ReadOnlySequence<T> içinde yer alan tek bir ardışık bellek segmenti tutan bir bağlı liste düğümünü temsil eder."
type: docs
weight: 800
url: /tr/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


Çok segmentli bir [ReadOnlySequence<T>](../readonlysequence/) içinde yer alan tek bir ardışık bellek segmenti tutan bir bağlı liste düğümünü temsil eder.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Segmentin tuttuğu öğelerin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Memory](./get_memory/)() const | Bu segmentin tuttuğu ardışık belleği alır. |
| [get_Next](./get_next/)() const | Dizideki bir sonraki segmenti alır. |
| [get_RunningIndex](./get_runningindex/)() const | Bu segmentin genel dizideki ilk öğesinin dizinini alır. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | Boş bir segment oluşturur. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | Verilen bellek bloğunu saran bir segment oluşturur. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | Bu segmentin tuttuğu ardışık belleği ayarlar. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | Dizideki bir sonraki segmenti ayarlar. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | Bu segmentin genel dizideki ilk öğesinin dizinini ayarlar. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
