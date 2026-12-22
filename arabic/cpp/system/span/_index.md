---
title: "فئة System::Span"
linktitle: "Span"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Span. تمثل منطقة متصلة من الذاكرة العشوائية مشابهة لـ std::span في C++20 في C++."
type: docs
weight: 6600
url: /ar/cpp/system/span/
---
## Span class


يمثل منطقة متصلة من الذاكرة العشوائية مشابهة لـ std::span في C++20.

```cpp
template<typename T>class Span : public System::Details::SpanCore<T, Span<T>, Span<T>>
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر في الـ span. توفر هذه الفئة طريقة آمنة من حيث النوع للعمل مع سلاسل متصلة من الكائنات. يمكن استخدامها لتغليف المصفوفات، مصفوفات المكدس، أو المؤشرات الخام مع الحفاظ على فحص الحدود. الـ [Span](./) لا يمتلك الذاكرة التي يشير إليها - فهو مجرد عرض للذاكرة الموجودة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Clear](./clear/)() const | يمسح محتويات الـ span عن طريق تعيين جميع العناصر إلى القيمة الافتراضية. |
| [Fill](./fill/)(const T\&) const | يملأ الـ span بالقيمة المحددة. |
| static [to_Span](./to_span/)(const typename BaseType::ArrayPtrT\&) | يحوِّل مصفوفة إلى [Span](./). |

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
