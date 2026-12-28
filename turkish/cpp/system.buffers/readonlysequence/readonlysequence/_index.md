---
title: "System::Buffers::ReadOnlySequence::ReadOnlySequence yapıcı"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ReadOnlySequence::ReadOnlySequence yapıcı. Boş bir ReadOnlySequence oluşturur C++'ta."
type: docs
weight: 100
url: /tr/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


Boş bir [ReadOnlySequence](../) oluşturur.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## Ayrıca Bakınız

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


Belirtilen bitişik belleği saran tek segmentli bir sıra oluşturur.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bellek | const ReadOnlyMemory\<T\>\& | Tek segmentli bir dizi olarak sarmalanacak bellek bloğu. |

## Ayrıca Bakınız

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


Başlangıç ve bitiş konumlarıyla tanımlanan bir aralıktan çok segmentli bir sıra oluşturur.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| başlangıç | const SequencePosition\& | İlk öğenin konumu. |
| end | const SequencePosition\& | Son öğenin bir sonrasındaki konum. |

## Ayrıca Bakınız

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


Segmentlerin bir bağlı listesinden çok segmentli bir sıra oluşturur.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Dizinin ilk segmenti. |
| startIndex | int32_t | İlk öğenin **startSegment** içindeki ofseti. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | Dizinin son segmenti. |
| endIndex | int32_t | Son öğenin **endSegment** içindeki bir sonrasındaki ofset. |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
