---
title: "فئة System::Buffers::ReadOnlySequence"
linktitle: "ReadOnlySequence"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Buffers::ReadOnlySequence. تمثل تسلسلًا من العناصر يمكن أن يكون مدعومًا إما بكتلة ذاكرة متصلة واحدة أو بقائمة مرتبطة من قطاعات الذاكرة المتصلة في C++."
type: docs
weight: 700
url: /ar/cpp/system.buffers/readonlysequence/
---
## ReadOnlySequence class


يمثل تسلسلًا من العناصر يمكن أن يكون مدعومًا إما بكتلة ذاكرة متصلة واحدة أو بقائمة مرتبطة من قطاعات الذاكرة المتصلة.

```cpp
template<typename T>class ReadOnlySequence : public System::Details::BoxableObjectBase
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في التسلسل. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(const ReadOnlySequence\&) const | يحدد ما إذا كان التسلسل الحالي يشير إلى النطاق نفسه مثل التسلسل المحدد. |
| static [get_Empty](./get_empty/)() | يحصل على النسخة الافتراضية (الفارغة) من [ReadOnlySequence](./). |
| [get_End](./get_end/)() const | يحصل على الموضع بعد العنصر الأخير في التسلسل. |
| [get_First](./get_first/)() const | يحصل على أول كتلة ذاكرة في التسلسل. |
| [get_FirstSpan](./get_firstspan/)() const | يحصل على أول كتلة ذاكرة في التسلسل كنطاق للقراءة فقط. |
| [get_IsEmpty](./get_isempty/)() const | يحدد ما إذا كان التسلسل فارغًا. |
| [get_IsSingleSegment](./get_issinglesegment/)() const | يحدد ما إذا كان التسلسل يتكون من كتلة ذاكرة متصلة واحدة. |
| [get_Length](./get_length/)() const | يحصل على عدد العناصر في التسلسل. |
| [get_Start](./get_start/)() const | يحصل على موضع العنصر الأول في التسلسل. |
| [GetHashCode](./gethashcode/)() const | يرجع رمز تجزئة للتسلسل الحالي. |
| [GetPosition](./getposition/)(int64_t) const | يحصل على الموضع عند الإزاحة الصفرية المحددة من بداية التسلسل. |
| [GetPosition](./getposition/)(int64_t, const SequencePosition\&) const | يحصل على الموضع عند الإزاحة الصفرية المحددة من موضع الأصل المعطى. |
| [operator!=](./operator!=/)(const ReadOnlySequence\&) const | يحدد ما إذا كان التسلسل الحالي يشير إلى نطاق مختلف عن التسلسل المحدد. |
| [operator==](./operator==/)(const ReadOnlySequence\&) const | يحدد ما إذا كان التسلسل الحالي يشير إلى النطاق نفسه مثل التسلسل المحدد. |
| [ReadOnlySequence](./readonlysequence/)() | ينشئ [ReadOnlySequence](./) فارغًا. |
| [ReadOnlySequence](./readonlysequence/)(const ReadOnlyMemory\<T\>\&) | ينشئ تسلسلًا من مقطع واحد يلتف حول الذاكرة المتصلة المحددة. |
| [ReadOnlySequence](./readonlysequence/)(const SequencePosition\&, const SequencePosition\&) | يقوم بإنشاء تسلسل متعدد القطاعات من نطاق محدد بنقطة بداية ونقطة نهاية. |
| [ReadOnlySequence](./readonlysequence/)(const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t, const SharedPtr\<ReadOnlySequenceSegment\<T\>\>\&, int32_t) | يقوم بإنشاء تسلسل متعدد القطاعات من قائمة مرتبطة من القطاعات. |
| [Slice](./slice/)(int64_t) const | ينشئ شريحة من التسلسل تبدأ من الإزاحة المحددة. |
| [Slice](./slice/)(int64_t, int64_t) const | ينشئ شريحة من التسلسل معرفة بنقطة بداية وطول. |
| [Slice](./slice/)(const SequencePosition\&, const SequencePosition\&) const | ينشئ شريحة من التسلسل معرفة بنقطة بداية ونقطة نهاية. |
| [TryGet](./tryget/)(SequencePosition\&, ReadOnlyMemory\<T\>\&, bool) const | يسترجع كتلة الذاكرة التي تحتوي على الموضع المحدد. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Empty](./empty/) | الكائن الافتراضي (الفارغ) [ReadOnlySequence](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [value_type](./value_type/) | نوع العنصر. |

## انظر أيضًا

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
