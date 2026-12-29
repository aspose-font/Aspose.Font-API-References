---
title: "منشئ System::Buffers::ReadOnlySequence::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::Buffers::ReadOnlySequence::ReadOnlySequence. يُنشئ ReadOnlySequence فارغًا في C++."
type: docs
weight: 100
url: /ar/cpp/system.buffers/readonlysequence/readonlysequence/
---
## ReadOnlySequence::ReadOnlySequence() constructor


يُنشئ [ReadOnlySequence](../) فارغًا.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence()=default
```

## انظر أيضًا

* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const ReadOnlyMemory\<T\>\&) constructor


ينشئ تسلسلًا من مقطع واحد يلتف حول الذاكرة المتصلة المحددة.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const ReadOnlyMemory<T> &memory)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة | const ReadOnlyMemory\<T\>\& | كتلة الذاكرة لتغليفها كسلسلة ذات مقطع واحد. |

## انظر أيضًا

* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SequencePosition\&, const SequencePosition\&) constructor


يقوم بإنشاء تسلسل متعدد القطاعات من نطاق محدد بنقطة بداية ونقطة نهاية.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SequencePosition &start, const SequencePosition &end)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| start | const SequencePosition\& | موضع العنصر الأول. |
| end | const SequencePosition\& | الموضع الذي يلي العنصر الأخير. |

## انظر أيضًا

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySequence::ReadOnlySequence(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) constructor


يقوم بإنشاء تسلسل متعدد القطاعات من قائمة مرتبطة من القطاعات.

```cpp
System::Buffers::ReadOnlySequence<T>::ReadOnlySequence(const SharedPtr<ReadOnlySequenceSegment<T>> &startSegment, int32_t startIndex, const SharedPtr<ReadOnlySequenceSegment<T>> &endSegment, int32_t endIndex)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| startSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | الجزء الأول من التسلسل. |
| startIndex | int32_t | الإزاحة للعنصر الأول داخل **startSegment**. |
| endSegment | const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\& | الجزء الأخير من التسلسل. |
| endIndex | int32_t | الإزاحة التي تلي العنصر الأخير داخل **endSegment**. |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySequenceSegment](../../readonlysequencesegment/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
