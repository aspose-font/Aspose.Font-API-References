---
title: "فئة System::Text::Json::Serialization::ConfigurationList"
linktitle: "ConfigurationList"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام الفئة System::Text::Json::Serialization::ConfigurationList في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد) في المجموعة. |
| [begin](./begin/)() const | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد) في النسخة المؤهلة بـ const من المجموعة. |
| [cbegin](./cbegin/)() const | يحصل على المؤشر الذي يشير إلى العنصر الأول المؤهل بـ const (إن وجد) في المجموعة. |
| [cend](./cend/)() const | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير المؤهل بـ const (إن وجد) في المجموعة. |
| [Clear](./clear/)() override | يحذف جميع العناصر من المجموعة. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير (إن وجد) في المجموعة. |
| [end](./end/)() const | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير (إن وجد) في النسخة المؤهلة بـ const من المجموعة. |
| [get_Count](./get_count/)() const override | يحصل على عدد العناصر في المجموعة. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | يتحقق مما إذا كانت المجموعة للقراءة فقط. |
| [GetEnumerator](./getenumerator/)() override | يحصل على المُعدِّد. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | يحصل على فهرس الظهور الأول للعنصر في الحاوية. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد)من النسخة المؤهلة بـ const من المجموعة. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد) في المجموعة. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير (إن وجد)من النسخة المؤهلة بـ const من المجموعة. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير (إن وجد) في المجموعة. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [const_iterator](./const_iterator/) | نوع المكرِّر الثابت. |
| [iterator](./iterator/) | نوع المكرِّر. |
| [iterator_holder_type](./iterator_holder_type/) | نوع مجموعة يكون أنواع المؤشرات الخاصة به مستخدمة كأنواع مؤشرات في المجموعة الحالية. |
| [virtualized_iterator](./virtualized_iterator/) | نوع افتراضي. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | نوع العنصر الافتراضي. |
## انظر أيضًا

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
