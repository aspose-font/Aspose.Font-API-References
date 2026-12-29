---
title: "System::Text::StringBuilder فئة"
linktitle: "StringBuilder"
second_title: "Aspose.Font لـ C++"
description: "System::Text::StringBuilder فئة. مخزن لتجميع السلسلة جزءًا بجزء. يمكن تخصيص هذا النوع إما على المكدس كنوع قيمة أو على الكومة باستخدام دالة System::MakeObject(). بمجرد تخصيص الكائن، لا تخلط بين هاتين الحالتين أبداً: وجود مؤشرات SmartPtr إلى كائنات مخصصة على المكدس ممنوع تمامًا في C++."
type: docs
weight: 2600
url: /ar/cpp/system.text/stringbuilder/
---
## StringBuilder class


[Buffer](../../system/buffer/) to accumulate string part by part. This type can be allocated either in stack as value type or in heap using [System::MakeObject()](../../system/makeobject/) function. Once the object is allocated, never mix up these two usecases: having [SmartPtr](../../system/smartptr/) pointers onto stack-allocated objects is strictly prohibited.

```cpp
class StringBuilder : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Append](./append/)(char_t) | يضيف حرفًا إلى builder. |
| [Append](./append/)(char_t, int) | يضيف أحرفًا إلى builder. |
| [Append](./append/)(const ArrayPtr\<char_t\>\&) | يضيف مصفوفة الأحرف إلى المُنشئ. |
| [Append](./append/)(const ArrayPtr\<char_t\>\&, int, int) | يضيف شريحة مصفوفة الأحرف إلى المُنشئ. |
| [Append](./append/)(const String\&) | يضيف السلسلة إلى المُنشئ. |
| [Append](./append/)(const String\&, int, int) | يضيف شريحة السلسلة إلى المُنشئ. |
| [Append](./append/)(const SharedPtr\<T\>\&) | يضيف تمثيل السلسلة للكائن إلى المُنشئ. |
| [Append](./append/)(const SharedPtr\<StringBuilder\>\&) | يضيف محتوى المُنشئ إلى المُنشئ. |
| [Append](./append/)(float) | يضيف قيمة عددية عائمة إلى المُنشئ. |
| [Append](./append/)(double) | يضيف قيمة عددية عائمة إلى المُنشئ. |
| [Append](./append/)(int) | يضيف قيمة عدد صحيح إلى المُنشئ. |
| [Append](./append/)(T) | يضيف قيمة حسابية إلى المُنشئ. |
| [Append](./append/)(E) | يضيف تمثيل السلسلة لقيمة التعداد إلى المُنشئ. |
| [AppendFormat](./appendformat/)(const String\&, const TArgs\&...) | يضيف سلسلة مُنسقة إلى المُنشئ. |
| [AppendFormat](./appendformat/)(const SharedPtr\<IFormatProvider\>\&, const String\&, const TArgs\&...) | يضيف سلسلة مُنسقة إلى المُنشئ. |
| [AppendLine](./appendline/)() | يضيف حرف سطر جديد إلى المُنشئ. |
| [AppendLine](./appendline/)(const String\&) | يضيف سلسلة متبوعة بحرف سطر جديد إلى المُنشئ. |
| [Clear](./clear/)() | يزيل جميع الأحرف من المُنشئ. |
| [CopyTo](./copyto/)(int, System::ArrayPtr\<char_t\> const\&, int, int) | ينسخ بيانات المُنشئ إلى مواضع المصفوفة الموجودة. |
| [EnsureCapacity](./ensurecapacity/)(int32_t) | يضمن أن سعة هذه الحالة من [System.Text.StringBuilder](./) لا تقل عن القيمة المحددة. |
| [get_Capacity](./get_capacity/)() const | يحصل على السعة الحالية للمُنشئ النصي. |
| [get_Length](./get_length/)() const | يحصل على طول السلسلة الحالية في المُنشئ. |
| [idx_get](./idx_get/)(int) const | يحصل على الحرف في الموضع المحدد. |
| [idx_set](./idx_set/)(int, char_t) | يضبط الحرف في الموضع المحدد. |
| [Insert](./insert/)(int, const String\&) | يدرج السلسلة في الموضع الثابت للمُنشئ. |
| [Insert](./insert/)(int32_t, const String\&, int32_t) | يدرج السلسلة المتكررة في الموضع الثابت للمُنشئ. |
| [Insert](./insert/)(int, char_t) | يدرج الحرف في الموضع الثابت للمُنشئ. |
| [Insert](./insert/)(int, const System::ArrayPtr\<char_t\>\&, int, int) | يدرج الأحرف في الموضع الثابت للمُنشئ. |
| [Insert](./insert/)(int, T) | يدرج القيمة في الموضع الثابت للمُنشئ. |
| [operator[]](./operator[]/)(int) const | يحصل على الحرف في الموضع المحدد. |
| [Remove](./remove/)(int, int) | يزيل الجزء من المُنشئ. |
| [Replace](./replace/)(const String\&, const String\&) | يستبدل الجزء الفرعي عبر المُنشئ. |
| [Replace](./replace/)(const String\&, const String\&, int, int) | يستبدل الجزء الفرعي عبر نطاق المُنشئ. |
| [Replace](./replace/)(char_t, char_t) | يستبدل الحرف عبر المُنشئ. |
| [Replace](./replace/)(char_t, char_t, int, int) | يستبدل الحرف عبر نطاق المُنشئ. |
| [set_Capacity](./set_capacity/)(int) | يضبط السعة الحالية لمُنشئ السلسلة. |
| [set_Length](./set_length/)(int) | يقص أو يمدد مُنشئ السلسلة إلى الطول المحدد. |
| [StringBuilder](./stringbuilder/)() | منشئ. |
| [StringBuilder](./stringbuilder/)(int) | منشئ. |
| [StringBuilder](./stringbuilder/)(const String\&) | منشئ. |
| [StringBuilder](./stringbuilder/)(const String\&, int) | منشئ. |
| [StringBuilder](./stringbuilder/)(const String\&, int, int, int) | منشئ. |
| [ToString](./tostring/)() const override | يحصل على السلسلة الموجودة حاليًا في المُنشئ. |
| [ToString](./tostring/)(int, int) const | يحصل على الجزء الفرعي الموجود حاليًا في المُنشئ. |
| [~StringBuilder](./~stringbuilder/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
