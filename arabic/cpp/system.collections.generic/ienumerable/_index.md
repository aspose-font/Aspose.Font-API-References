---
title: "فئة System::Collections::Generic::IEnumerable"
linktitle: "IEnumerable"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::Generic::IEnumerable. واجهة الكائن التي توفر عدّادًا للعناصر المحتواة في C++."
type: docs
weight: 2300
url: /ar/cpp/system.collections.generic/ienumerable/
---
## IEnumerable class


واجهة كائن يوفر مُعددًا على العناصر المحتواة.

```cpp
template<typename T>class IEnumerable : public virtual System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [begin](./begin/)() | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد) في المجموعة. لا يمكن استخدام هذا المؤشر لتغيير الكائن المشار إليه لأن [GetEnumerator()](./getenumerator/) يُعيد نسخةً من الكائن من النوع T. |
| [begin](./begin/)() const | يحصل على المؤشر الذي يشير إلى العنصر الأول (إن وجد) في النسخة المؤهلة بـ const من المجموعة. |
| [cbegin](./cbegin/)() const | يحصل على المؤشر الذي يشير إلى العنصر الأول المؤهل بـ const (إن وجد) في المجموعة. |
| [cend](./cend/)() const | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير المؤهل بـ const (إن وجد) في المجموعة. |
| [end](./end/)() | يحصل على المؤشر الذي يشير مباشرةً بعد العنصر الأخير (إن وجد) في المجموعة. لا يمكن استخدام هذا المؤشر لتغيير الكائن المشار إليه لأن [GetEnumerator()](./getenumerator/) يُعيد نسخةً من الكائن من النوع T. |
| [end](./end/)() const | يحصل على المؤشر الذي يشير مباشرة بعد العنصر الأخير (إن وجد) في النسخة المؤهلة بـ const من المجموعة. |
| virtual [GetEnumerator](./getenumerator/)() | يحصل على المُعدِّد. |
| [LINQ_Aggregate](./linq_aggregate/)(const Func\<T, T, T\>\&) | يطبق دالة تراكم على تسلسل. |
| [LINQ_All](./linq_all/)(std::function\<bool(T)>) | يحدد ما إذا كانت جميع عناصر التسلسل تحقق شرطًا. |
| [LINQ_Any](./linq_any/)() | يحدد ما إذا كان التسلسل يحتوي على أي عناصر. |
| [LINQ_Any](./linq_any/)(std::function\<bool(T)>) | يحدد ما إذا كان هناك أي عنصر في التسلسل موجود أو يحقق شرطًا. |
| [LINQ_Average](./linq_average/)() | يحسب المتوسط لتسلسل من القيم الرقمية. |
| [LINQ_Average](./linq_average/)(const Func\<T, ResultType\>\&) | يحسب المتوسط لتسلسل من القيم التي يتم الحصول عليها عن طريق استدعاء دالة تحويل على كل عنصر من عناصر التسلسل الإدخالي. |
| [LINQ_Average](./linq_average/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Cast](./linq_cast/)() | يحوِّل العناصر إلى النوع المحدد. |
| [LINQ_Cast](./linq_cast/)() |  |
| [LINQ_Concat](./linq_concat/)(SharedPtr\<IEnumerable\<T\>\>) | يضمّ تسلسلين. |
| [LINQ_Contains](./linq_contains/)(T) | يحدد ما إذا كان التسلسل يحتوي على قيمة محددة. |
| [LINQ_Count](./linq_count/)() | يعيد عدد العناصر في التسلسل (محسوبًا عن طريق العد المباشر). |
| [LINQ_Count](./linq_count/)(const Func\<T, bool\>\&) | يعيد عدد العناصر في التسلسل التي تحقق الشرط المحدد. |
| [LINQ_Distinct](./linq_distinct/)() | يعيد العناصر المتميزة من تسلسل باستخدام مُقارن المساواة الافتراضي لمقارنة القيم. |
| [LINQ_ElementAt](./linq_elementat/)(int) | يعيد العنصر الموجود عند فهرس محدد في تسلسل. |
| [LINQ_ElementAtOrDefault](./linq_elementatordefault/)(int) | يعيد العنصر الموجود عند فهرس محدد في تسلسل. |
| [LINQ_First](./linq_first/)() | يعيد العنصر الأول في تسلسل. |
| [LINQ_First](./linq_first/)(const Func\<T, bool\>\&) | يعيد العنصر الأول في تسلسل الذي يحقق الشرط المحدد. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)() | يعيد العنصر الأول في تسلسل، أو قيمة افتراضية إذا كان التسلسل فارغًا. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)(std::function\<bool(T)>) | يعيد العنصر الأول في التسلسل الذي يحقق شرطًا أو قيمة افتراضية إذا لم يُعثر على مثل هذا العنصر. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>) | يجمع عناصر تسلسل. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>, System::Func\<T, Element\>) | يجمع عناصر تسلسل. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>) |  |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>, System::Func\<Source, Element\>) |  |
| [LINQ_Last](./linq_last/)() | يعيد العنصر الأخير في تسلسل. |
| [LINQ_LastOrDefault](./linq_lastordefault/)() | يعيد العنصر الأخير في تسلسل، أو قيمة افتراضية إذا كان التسلسل فارغًا. |
| [LINQ_Max](./linq_max/)() | يعيد العنصر الأقصى في التسلسل. |
| [LINQ_Max](./linq_max/)(const Func\<T, ResultType\>\&) | يستدعي دالة تحويل على كل عنصر من تسلسل عام ويعيد القيمة القصوى الناتجة. |
| [LINQ_Max](./linq_max/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Min](./linq_min/)() | يعيد العنصر الأدنى في التسلسل. |
| [LINQ_Min](./linq_min/)(const Func\<T, ResultType\>\&) | يستدعي دالة تحويل على كل عنصر من تسلسل عام ويعيد القيمة الدنيا الناتجة. |
| [LINQ_Min](./linq_min/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_OfType](./linq_oftype/)() | يفلتر عناصر التسلسل بناءً على النوع المحدد. |
| [LINQ_OfType](./linq_oftype/)() |  |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<T, Key\>\&) | يرتب عناصر التسلسل بترتيب تصاعدي وفقًا لقيم المفاتيح التي يحددها keySelector. |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<Source, Key\>\&) |  |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<T, Key\>\&) | يرتب عناصر التسلسل بترتيب تنازلي وفقًا لقيم المفاتيح التي يحددها keySelector. |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<Source, Key\>\&) |  |
| [LINQ_Reverse](./linq_reverse/)() | يعكس ترتيب العناصر في التسلسل. |
| [LINQ_Select](./linq_select/)(const Func\<T, ResultType\>\&) | يحوّل عناصر التسلسل. |
| [LINQ_Select](./linq_select/)(const Func\<T, int32_t, ResultType\>\&) | يحوّل كل عنصر من التسلسل إلى شكل جديد من خلال دمج فهرس العنصر. |
| [LINQ_Select](./linq_select/)(const Func\<Source, Result\>\&) |  |
| [LINQ_Select](./linq_select/)(const Func\<Source, int32_t, Result\>\&) |  |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<T, SharedPtr\<IEnumerable\<ResultType\>\>\>\&) | يُسقط كل عنصر من التسلسل ويجمع التسلسلات الناتجة في تسلسل واحد. |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<Source, SharedPtr\<IEnumerable\<Result\>\>\>\&) |  |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>, const SharedPtr\<IEqualityComparer\<T\>\>\&) | يقارن تسلسلين. |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>) | يقارن تسلسلين. |
| [LINQ_Single](./linq_single/)() | يعيد العنصر الوحيد في التسلسل ويرمي استثناءً إذا كان عدد العناصر صفرًا أو أكثر من واحد. |
| [LINQ_Single](./linq_single/)(const Func\<T, bool\>\&) | يعيد العنصر الوحيد في التسلسل الذي يحقق شرطًا ويرمي استثناءً إذا كان عدد هذه العناصر صفرًا أو أكثر من واحد. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)() | يعيد العنصر الوحيد في التسلسل أو القيمة الافتراضية إذا كان عدد العناصر صفرًا أو أكثر من واحد. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)(const Func\<T, bool\>\&) | يعيد العنصر الوحيد في التسلسل الذي يحقق شرطًا أو القيمة الافتراضية إذا كان عدد هذه العناصر صفرًا أو أكثر من واحد. |
| [LINQ_Skip](./linq_skip/)(int32_t) | يتخطى عددًا محددًا من العناصر المتتالية من بداية التسلسل ويعيد البقية. |
| [LINQ_Sum](./linq_sum/)() | يحسب مجموع جميع العناصر في التسلسل. |
| [LINQ_Sum](./linq_sum/)(const Func\<T, ResultType\>\&) | يحسب مجموع جميع العناصر في التسلسل. |
| [LINQ_Sum](./linq_sum/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Take](./linq_take/)(int32_t) | يعيد عددًا محددًا من العناصر المتتالية من بداية التسلسل. |
| [LINQ_ToArray](./linq_toarray/)() | ينشئ مصفوفة من تسلسل. |
| [LINQ_ToList](./linq_tolist/)() | ينشئ [List<T>](../list/) من تسلسل. |
| [LINQ_Where](./linq_where/)(std::function\<bool(T)>) | يفلتر تسلسلًا بناءً على الشرط المحدد. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) | يطبق دالة محددة على العناصر المقابلة في تسلسلين، منتجًا تسلسلًا للنتائج. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) |  |
| virtual [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const | يحصل على تنفيذ begin const iterator للحاوية الحالية. |
| virtual [virtualizeBeginIterator](./virtualizebeginiterator/)() | يحصل على تنفيذ begin iterator للحاوية الحالية. |
| virtual [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const | يحصل على تنفيذ end const iterator للحاوية الحالية. |
| virtual [virtualizeEndIterator](./virtualizeenditerator/)() | يحصل على تنفيذ end iterator للحاوية الحالية. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [const_iterator](./const_iterator/) | نوع المكرِّر الثابت. |
| [IEnumeratorType](./ienumeratortype/) | معلومات RTTI. |
| [iterator](./iterator/) | نوع المكرِّر. |
| [ValueType](./valuetype/) |  |
| [virtualized_iterator](./virtualized_iterator/) | نوع القاعدة للمكرر الداخلي. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | نوع العنصر للمكرر الداخلي. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
