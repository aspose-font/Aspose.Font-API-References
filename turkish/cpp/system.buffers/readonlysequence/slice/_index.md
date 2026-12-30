---
title: "System::Buffers::ReadOnlySequence::Slice method"
linktitle: "Slice"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ReadOnlySequence::Slice method. C++'ta bir başlangıç ve bitiş konumu ile tanımlanan dizinin bir dilimini oluşturur."
type: docs
weight: 1400
url: /tr/cpp/system.buffers/readonlysequence/slice/
---
## ReadOnlySequence::Slice(const SequencePosition\&, const SequencePosition\&) const method


Başlangıç ve bitiş konumlarıyla tanımlanan sıranın bir dilimini oluşturur.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(const SequencePosition &start, const SequencePosition &end) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| başlangıç | const SequencePosition\& | Dilimin ilk öğesinin konumu. |
| end | const SequencePosition\& | Dilimin son öğesinin bir sonrasındaki konum. |

### ReturnValue

İstenen alt aralığı temsil eden bir [ReadOnlySequence](../).

## Ayrıca Bakınız

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t) const method


Verilen ofsetten başlayan sıranın bir dilimini oluşturur.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| başlangıç | int64_t | Dilimin ilk öğesinin ofseti. |

### ReturnValue

İstenen alt aralığı temsil eden bir [ReadOnlySequence](../).

## Ayrıca Bakınız

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::Slice(int64_t, int64_t) const method


Başlangıç ve uzunlukla tanımlanan sıranın bir dilimini oluşturur.

```cpp
ReadOnlySequence System::Buffers::ReadOnlySequence<T>::Slice(int64_t start, int64_t length) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| başlangıç | int64_t | Dilimin ilk öğesinin ofseti. |
| uzunluk | int64_t | Dilimin içindeki öğe sayısı. |

### ReturnValue

İstenen alt aralığı temsil eden bir [ReadOnlySequence](../).

## Ayrıca Bakınız

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
