---
title: "فئة System::Collections::ObjectModel::Collection"
linktitle: "Collection"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::ObjectModel::Collection. النوع الأساسي للمجموعة العامة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 100
url: /ar/cpp/system.collections.objectmodel/collection/
---
## Collection class


النوع الأساسي للمجموعة العامة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
template<class T>class Collection : public System::Collections::Generic::IList<T>
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر. |
## Nested classes

* Class [reverse_iterator_prototype](./reverse_iterator_prototype/)
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const T\&) override | يضيف القيمة إلى الحاوية. |
| [Clear](./clear/)() override | يحذف جميع العناصر. |
| [Collection](./collection/)() | ينشئ مجموعة فارغة. |
| [Collection](./collection/)(SharedPtr\<Generic::IList\<T\>\>) |  |
| [Contains](./contains/)(const T\&) const override | يتحقق مما إذا كان العنصر موجودًا في المجموعة. |
| [CopyTo](./copyto/)(ArrayPtr\<T\>, int) override | ينسخ عناصر المجموعة إلى عناصر مصفوفة موجودة. |
| [crbegin](./crbegin/)() const | يحصل على مكرّر عكسي للعنصر الأخير المؤهل كـ const في المجموعة (الأول في الاتجاه العكسي). |
| [crend](./crend/)() const | يحصل على مكرّر عكسي لعنصر غير موجود مؤهل كـ const قبل بداية المجموعة. |
| [get_Count](./get_count/)() const override | يحصل على عدد العناصر. |
| [get_Items](./get_items/)() | مستخرج بنية البيانات الداخلية. |
| [get_Items](./get_items/)() const | مستخرج بنية البيانات الداخلية. |
| [GetEnumerator](./getenumerator/)() override | يحصل على المُعدِّد للتنقل عبر المجموعة. |
| [idx_get](./idx_get/)(int) const override | يحصل على القيمة عند الفهرس المحدد. |
| [idx_set](./idx_set/)(int, T) override | يضبط القيمة في الفهرس المحدد. |
| [IndexOf](./indexof/)(const T\&) const override | يبحث عن عنصر في المجموعة. |
| [Insert](./insert/)(int, const T\&) override | يدرج العنصر في الموضع المحدد. |
| [operator[]](./operator[]/)(int) | يحصل على القيمة عند الفهرس المحدد. |
| [operator[]](./operator[]/)(int) const | يحصل على القيمة عند الفهرس المحدد. |
| [rbegin](./rbegin/)() | يحصل على مكرّر عكسي للعنصر الأخير في المجموعة (الأول في الاتجاه العكسي). |
| [rbegin](./rbegin/)() const | يحصل على مكرّر عكسي للعنصر الأخير في المجموعة المؤهلة كـ const (الأول في الاتجاه العكسي). |
| [Remove](./remove/)(const T\&) override | يزيل العنصر المحدد. |
| [RemoveAt](./removeat/)(int) override | يزيل العنصر في الموضع المحدد. |
| [rend](./rend/)() | يحصل على مكرّر عكسي لعنصر غير موجود قبل بداية المجموعة. |
| [rend](./rend/)() const | يحصل على مكرّر عكسي لعنصر غير موجود قبل بداية المجموعة المؤهلة كـ const. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | يجعل المؤشرات المخزنة ضعيفة (إن كان ذلك ممكنًا). |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | يحصل على تنفيذ begin const iterator للحاوية الحالية. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | يحصل على تنفيذ begin iterator للحاوية الحالية. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | يحصل على تنفيذ end const iterator للحاوية الحالية. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | يحصل على تنفيذ end iterator للحاوية الحالية. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [const_reverse_iterator](./const_reverse_iterator/) |  |
| [reverse_iterator](./reverse_iterator/) |  |

## انظر أيضًا

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Collections::ObjectModel](../)
* Library [Aspose.Font for C++](../../)
