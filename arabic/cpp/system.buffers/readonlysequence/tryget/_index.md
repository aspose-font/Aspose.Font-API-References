---
title: "طريقة System::Buffers::ReadOnlySequence::TryGet"
linktitle: "TryGet"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::ReadOnlySequence::TryGet. تسترجع كتلة الذاكرة التي تحتوي على الموضع المحدد في C++."
type: docs
weight: 1500
url: /ar/cpp/system.buffers/readonlysequence/tryget/
---
## ReadOnlySequence::TryGet method


يسترجع كتلة الذاكرة التي تحتوي على الموضع المحدد.

```cpp
bool System::Buffers::ReadOnlySequence<T>::TryGet(SequencePosition &position, ReadOnlyMemory<T> &memory, bool advance) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الموضع | SequencePosition\& | عند الإدخال، موضع يحدد مقطعًا. عند الإخراج، يتم تحديثه إلى موضع العنصر الأول من المقطع التالي (إذا كان **advance** صحيحًا)، أو يبقى في نهاية الذاكرة المرجعة otherwise. |
| الذاكرة | ReadOnlyMemory\<T\>\& | عند عودة هذه الطريقة، يحتوي على كتلة الذاكرة التي تبدأ من الموضع المعطى. |
| advance | bool | صحيح لتقدم الموضع إلى المقطع التالي بعد القراءة. |

### ReturnValue

صحيح إذا تم العثور على مقطع وتم ملء **memory**؛ وإلا، خطأ.

## انظر أيضًا

* Class [SequencePosition](../../../system/sequenceposition/)
* Class [ReadOnlyMemory](../../../system/readonlymemory/)
* Class [ReadOnlySequence](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
