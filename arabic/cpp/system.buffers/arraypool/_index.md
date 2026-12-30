---
title: "فئة System::Buffers::ArrayPool"
linktitle: "ArrayPool"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Buffers::ArrayPool. توفر مجموعة آمنة للخطوط المتعددة لإعادة استخدام مثيلات المصفوفات المُدارة (ArrayPtr<T>) في C++."
type: docs
weight: 200
url: /ar/cpp/system.buffers/arraypool/
---
## ArrayPool class


توفر مجموعة آمنة للخطوط المتعددة لإعادة استخدام مثيلات المصفوفات المُدارة ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع العناصر التي تحتفظ بها المصفوفات المجمعة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | ينشئ مثلاً من [ArrayPool](./). |
| static [Create](./create/)(int32_t, int32_t) | ينشئ مثلاً جديداً للمجموعة مع خيارات تكوين مخصصة. |
| static [get_Shared](./get_shared/)() | يسترجع مثيل المجموعة المشتركة على مستوى العملية. يتم إنشاء المثيل بشكل كسول عند أول وصول وتكوينه بالخيارات الافتراضية. |
| [Rent](./rent/)(int32_t) | يحصل على مخزن يكون طوله على الأقل **minimumLength**. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | يعيد مخزنًا مستأجرًا مسبقًا إلى المجموعة. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
