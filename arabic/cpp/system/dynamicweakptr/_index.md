---
title: "System::DynamicWeakPtr فئة"
linktitle: "DynamicWeakPtr"
second_title: "Aspose.Font لـ C++"
description: "System::DynamicWeakPtr فئة. فئة مؤشر ذكي تتعقب أوضاع المؤشرات للمعاملات القالبية للكائن المخزن وتحدّثها بعد كل إسناد. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت في C++."
type: docs
weight: 2400
url: /ar/cpp/system/dynamicweakptr/
---
## DynamicWeakPtr class


فئة المؤشر الذكي التي تتعقب أوضاع المؤشرات للمعاملات القالبية للكائن المخزن وتحدّثها بعد كل إسناد. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت.

```cpp
template<typename T,SmartPtrMode,unsigned int ...>class DynamicWeakPtr : public System::SmartPtr<T>
```


| معامل | الوصف |
| --- | --- |
| Pointee | نوع. |
| trunkMode | وضع المؤشر الذكي نفسه، مشترك أو ضعيف. |
| weakLeafs | فهارس معاملات القالب للنوع المخزن التي يجب تعيينها إلى وضع المؤشر الضعيف. |
## Nested classes

* Class [Reference](./reference/)
## الطرق

| طريقة | الوصف |
| --- | --- |
| [DynamicWeakPtr](./dynamicweakptr/)(std::nullptr_t) | ينشئ مؤشرًا ذكيًا فارغًا. |
| [DynamicWeakPtr](./dynamicweakptr/)(Pointee_ *) | ينشئ مؤشرًا ذكيًا يشير إلى الكائن المعطى. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr_\&) | ينشئ المؤشر الذكي عبر النسخ. |
| [DynamicWeakPtr](./dynamicweakptr/)(const SmartPtr\<Q\>\&) | ينشئ المؤشر الذكي عبر النسخ. |
| [DynamicWeakPtr](./dynamicweakptr/)(const DynamicWeakPtr_\&) | ينشئ المؤشر الذكي عبر النسخ. |
| [DynamicWeakPtr](./dynamicweakptr/)(SmartPtr_\&&) | ينشئ المؤشر الذكي عبر النقل. |
| [operator=](./operator=/)(SmartPtr_\&&) | يعين المؤشر الذكي عبر النقل. |
| [operator=](./operator=/)(const SmartPtr_\&) | يعين المؤشر الذكي عبر النسخ. |
| [operator=](./operator=/)(const SmartPtr\<Q\>\&) | يعين المؤشر الذكي عبر النسخ. |
| [operator=](./operator=/)(typename SmartPtr_::Pointee_ *) | يعين المؤشر الذكي. |
| [operator=](./operator=/)(std::nullptr_t) | يضبط المؤشر الذكي إلى فارغ. |
| [operator==](./operator==/)(std::nullptr_t) const | يتحقق مما إذا كان المؤشر الذكي null. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [DynamicWeakPtr_](./dynamicweakptr_/) | اسم مستعار للنوع نفسه. |
| [Pointee_](./pointee_/) | اسم مستعار لنوع Pointee. |
| [SmartPtr_](./smartptr_/) | [SmartPtr](../smartptr/) اسم مستعار لفئة الأساس. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
