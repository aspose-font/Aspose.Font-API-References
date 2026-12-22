---
title: "System::Index فئة"
linktitle: "Index"
second_title: "Aspose.Font لـ C++"
description: "System::Index فئة. تمثل فهرسًا في مجموعة. يمكن أن يكون الفهرس من البداية أو من النهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 4300
url: /ar/cpp/system/index/
---
## Index class


تمثل فهرسًا في مجموعة. يمكن أن يكون الفهرس من البداية أو من النهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../smartptr/) لإدارة كائنات هذا النوع.

```cpp
class Index : public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | يحدد ما إذا كانت النسخة الحالية والـ [Index](./) المحدد يمثلان نفس الموضع. |
| static [FromEnd](./fromend/)(int32_t) | ينشئ [Index](./) يكون نسبياً إلى نهاية المجموعة. |
| static [get_End](./get_end/)() | يحصل على كائن [Index](./) يمثل نهاية مجموعة. |
| [get_IsFromEnd](./get_isfromend/)() const | يحصل على قيمة تشير إلى ما إذا كان الفهرس من النهاية. |
| static [get_Start](./get_start/)() | يحصل على كائن [Index](./) يمثل بداية مجموعة. |
| [get_Value](./get_value/)() const | يحصل على قيمة الفهرس. |
| [GetHashCode](./gethashcode/)() const | يرجع رمز تجزئة للفهرس الحالي. |
| [GetOffset](./getoffset/)(int32_t) const | يحوّل الـ[Index](./) الحالي إلى إزاحة من بداية مجموعة بالطول المحدد. |
| [Index](./index/)() | يبني مثيلاً يمثل بداية مجموعة. |
| [Index](./index/)(int32_t) | يبني مثيلاً يمثل الموضع المحدد من بداية مجموعة. |
| [Index](./index/)(int32_t, bool) | يبني مثيلاً يمثل الفهرس المحدد. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
