---
title: "System::Collections::Generic::ICollection فئة"
linktitle: "ICollection"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::ICollection فئة. واجهة مجموعة من العناصر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 2000
url: /ar/cpp/system.collections.generic/icollection/
---
## ICollection class


واجهة مجموعة من العناصر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
template<typename T>class ICollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Add](./add/)(const T\&) | يضيف عنصرًا إلى المجموعة. |
| virtual [Clear](./clear/)() | يحذف جميع العناصر من المجموعة. |
| virtual [Contains](./contains/)(const T\&) const | يتحقق مما إذا كان العنصر موجودًا في المجموعة. |
| virtual [CopyTo](./copyto/)(System::ArrayPtr\<T\>, int) | ينسخ جميع عناصر المجموعة إلى عناصر مصفوفة موجودة. |
| virtual [get_Count](./get_count/)() const | يحصل على عدد العناصر في المجموعة. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | يتحقق مما إذا كانت المجموعة للقراءة فقط. |
| [get_SyncRoot](./get_syncroot/)() const | يحصل على الكائن الذي يتم مزامنة المجموعة من خلاله. |
| [ICollection](./icollection/)() | المنشئ الافتراضي. |
| [ICollection](./icollection/)(const ICollection\&) | منشئ النسخ. |
| [ICollection](./icollection/)(ICollection\&&) | منشئ نقل. |
| [operator=](./operator=/)(ICollection\&&) | عامل إسناد النقل. |
| [operator=](./operator=/)(const ICollection\&) | عامل إسناد النقل. |
| virtual [Remove](./remove/)(const T\&) | يحذف العنصر من المجموعة. |
| virtual [~ICollection](./~icollection/)() | المدمر. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ThisType](./thistype/) | اسم نوع المجموعة. |
| [ValueType](./valuetype/) | معلومات RTTI. |

## انظر أيضًا

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
