---
title: "فئة System::WeakPtr"
linktitle: "WeakPtr"
second_title: "Aspose.Font لـ C++"
description: "فئة System::WeakPtr. فئة فرعية من System::SmartPtr تقوم بتعيين نفسها إلى وضع الضعف عند الإنشاء. يرجى ملاحظة أن هذه الفئة لا تضمن بقاء مثيلها في وضع الضعف دائماً حيث لا يزال set_Mode() قابلاً للوصول. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت في C++."
type: docs
weight: 8400
url: /ar/cpp/system/weakptr/
---
## WeakPtr class


فئة فرعية من [System::SmartPtr](../smartptr/) التي تضبط نفسها على الوضع الضعيف عند الإنشاء. يرجى ملاحظة أن هذه الفئة لا تضمن أن مثيلها سيظل دائمًا في الوضع الضعيف لأن [set_Mode()](../smartptr/set_mode/) لا يزال قابلًا للوصول. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت.

```cpp
template<class T>class WeakPtr : public System::SmartPtr<T>
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر المشار إليه. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [expired](./expired/)() const | يتحقق مما إذا كان الكائن المشار إليه قد تم حذفه بالفعل. |
| [get_weak](./get_weak/)() const | يحصل على الكائن المشار إليه. يؤكد أن المؤشر في الوضع الضعيف. |
| [operator=](./operator=/)(Q\&&) | يعين قيمة للمؤشر الضعيف. يستدعي عامل الإسناد المحدد لـ [SmartPtr_](./smartptr_/). |
| [operator==](./operator==/)(std::nullptr_t) const | يتحقق مما إذا كان المؤشر الضعيف فارغًا. |
| [WeakPtr](./weakptr/)(std::nullptr_t) | ينشئ مؤشرًا فارغًا. |
| [WeakPtr](./weakptr/)(Pointee_ *) | ينشئ مؤشرًا ضعيفًا إلى الكائن المعطى. |
| [WeakPtr](./weakptr/)(const SmartPtr_\&) | ينشئ مؤشرًا ضعيفًا يشير إلى نفس المؤشر الذي يشير إليه ptr. |
| [WeakPtr](./weakptr/)(const SmartPtr\<Q\>\&) | ينشئ مؤشرًا ضعيفًا يشير إلى نفس المؤشر الذي يشير إليه x. |
| [WeakPtr](./weakptr/)(const WeakPtr_\&) | ينشئ نسخة من المؤشر الضعيف عبر النسخ. |
| [WeakPtr](./weakptr/)(const WeakPtr\<Q\>\&) | ينشئ نسخة من المؤشر الضعيف عبر النسخ. |
| [WeakPtr](./weakptr/)(SmartPtr_\&&) | ينشئ نسخة من المؤشر الضعيف عبر النقل. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Pointee_](./pointee_/) | اسم مستعار لنوع العنصر المشار إليه. |
| [SmartPtr_](./smartptr_/) | اسم مستعار للفئة المقابلة لـ [SmartPtr](../smartptr/). |
| [WeakPtr_](./weakptr_/) | اسم مستعار لنوع الذات. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
