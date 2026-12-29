---
title: "الفئة System::Buffers::ReadOnlySequenceSegment"
linktitle: "ReadOnlySequenceSegment"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Buffers::ReadOnlySequenceSegment. تمثل عقدة قائمة مرتبطة تحتفظ بقطاع ذاكرة متصل واحد يشارك في ReadOnlySequence<T> متعدد القطاعات في C++."
type: docs
weight: 800
url: /ar/cpp/system.buffers/readonlysequencesegment/
---
## ReadOnlySequenceSegment class


تمثل عقدة قائمة مرتبطة تحتفظ بقطاع ذاكرة متصل واحد يشارك في [ReadOnlySequence<T>](../readonlysequence/) متعدد القطاعات.

```cpp
template<typename T>class ReadOnlySequenceSegment : public System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر التي يحملها القطاع. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Memory](./get_memory/)() const | يحصل على الذاكرة المتصلة التي يحملها هذا القطاع. |
| [get_Next](./get_next/)() const | يحصل على القطاع التالي في التسلسل. |
| [get_RunningIndex](./get_runningindex/)() const | يحصل على فهرس العنصر الأول لهذا القطاع داخل التسلسل الكامل. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/)() | ينشئ قطاعًا فارغًا. |
| explicit [ReadOnlySequenceSegment](./readonlysequencesegment/)(const ReadOnlyMemory\<T\>\&) | ينشئ قطاعًا يلتف حول كتلة الذاكرة المعطاة. |
| [set_Memory](./set_memory/)(const ReadOnlyMemory\<T\>\&) | يضبط الذاكرة المتصلة التي يحملها هذا القطاع. |
| [set_Next](./set_next/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&) | يضبط القطاع التالي في التسلسل. |
| [set_RunningIndex](./set_runningindex/)(int64_t) | يضبط فهرس العنصر الأول لهذا القطاع داخل التسلسل الكامل. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
