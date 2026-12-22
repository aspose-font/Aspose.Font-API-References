---
title: "فئة System::Object"
linktitle: "Object"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Object. الفئة الأساسية التي تمكّن من استخدام الأساليب المتاحة لفئة System.Object في C#. يجب أن ترث جميع الفئات غير البسيطة المستخدمة في البيئة المترجمة منها في C++."
type: docs
weight: 5400
url: /ar/cpp/system/object/
---
## Object class


الفئة الأساسية التي تمكّن من استخدام الأساليب المتاحة لفئة [System.Object](./) في C#. يجب أن ترث جميع الفئات غير البسيطة المستخدمة في البيئة المترجمة منها.

```cpp
class Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Equals](./equals/)(ptr) | يقارن الكائنات باستخدام دلالات C# [Object.Equals](./equals/). |
| static [Equals](./equals/)(T1 const\&, T2 const\&) | يقارن كائنات النوع المرجعي بأسلوب C#. |
| static [Equals](./equals/)(T1 const\&, T2 const\&) | يقارن كائنات النوع القيمي بأسلوب C#. |
| static [Equals](./equals/)(float const\&, float const\&) | يحاكي مقارنة النقطة العائمة بأسلوب C# حيث تُعتبر قيمتا NaN متساويتين رغم أن معيار IEC 60559:1989 يحدد أن NaN لا يساوي أي قيمة، بما في ذلك NaN. |
| static [Equals](./equals/)(double const\&, double const\&) | يحاكي مقارنة النقطة العائمة بأسلوب C# حيث تُعتبر قيمتا NaN متساويتين رغم أن معيار IEC 60559:1989 يحدد أن NaN لا يساوي أي قيمة، بما في ذلك NaN. |
| virtual [FastCast](./fastcast/)(const Details::FastRttiBase\&, void **) const | لأغراض داخلية فقط. |
| [GetCounter](./getcounter/)() | يحصل على بنية عداد المرجع المرتبط بالكائن. |
| virtual [GetHashCode](./gethashcode/)() const | نظير طريقة C# [Object.GetHashCode()](./gethashcode/). يتيح تجزئة الكائنات المخصصة. |
| virtual [GetType](./gettype/)() const | يحصل على النوع الفعلي للكائن. نظير استدعاء C# [System.Object.GetType()](./gettype/). |
| virtual [Is](./is/)(const TypeInfo\&) const | تحقق مما إذا كان الكائن يمثل مثيلًا للنوع الموصوف بـ targetType. نظير عامل C# 'is'. |
| [Lock](./lock/)() | ينفّذ قفل تعبير lock() في C#. استدعِه مباشرةً أو استخدم كائن الحراسة [LockContext](../lockcontext/). |
| virtual [MemberwiseClone](./memberwiseclone/)() const | نظير طريقة C# [Object.MemberwiseClone()](./memberwiseclone/). يتيح استنساخ الأنواع المخصصة. |
| [Object](./object/)() | ينشئ كائنًا. يهيئ جميع هياكل البيانات الداخلية. |
| [Object](./object/)(Object const\&) | منشئ النسخ. لا ينسخ شيئًا فعليًا، بل يهيئ كائنًا جديدًا ويسمح بإنشاء نسخ فرعية. |
| [operator=](./operator=/)(Object const\&) | عامل الإسناد. لا ينسخ شيئًا فعليًا، بل يهيئ كائنًا جديدًا ويسمح بإنشاء نسخ فرعية. |
| static [ReferenceEquals](./referenceequals/)(ptr const\&, ptr const\&) | يقارن الكائنات بالمرجع. |
| static [ReferenceEquals](./referenceequals/)(T const\&, T const\&) | يقارن الكائنات بالمرجع. |
| static [ReferenceEquals](./referenceequals/)(T const\&, std::nullptr_t) | يقارن بالمرجع كائن النوع القيمي مع nullptr. |
| [ReferenceEquals](./referenceequals/)(String const\&, std::nullptr_t) | تخصيص [Object::ReferenceEquals](./referenceequals/) لحالة السلسلة و nullptr. |
| [ReferenceEquals](./referenceequals/)(String const\&, String const\&) | تخصيص [Object::ReferenceEquals](./referenceequals/) لحالة السلاسل. |
| [RemovedSharedRefs](./removedsharedrefs/)(int) | يقلل عدّاد المرجع المشترك بالقيمة المحددة. |
| virtual [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [SharedCount](./sharedcount/)() const | يحصل على القيمة الحالية لعداد المرجع المشترك. |
| [SharedRefAdded](./sharedrefadded/)() | يزيد عدّاد المرجع المشترك. لا ينبغي استدعاؤه مباشرةً؛ بل استخدم المؤشرات الذكية أو ThisProtector. |
| [SharedRefRemovedSafe](./sharedrefremovedsafe/)() | ينقص ويعيد عدّاد المرجع المشترك. لا ينبغي استدعاؤه مباشرةً؛ بل استخدم المؤشرات الذكية أو ThisProtector. |
| virtual [ToString](./tostring/)() const | نظير طريقة C# [Object.ToString()](./tostring/). يتيح تحويل الكائنات المخصصة إلى سلسلة. |
| static [Type](./type/)() | ينفّذ بنية typeof([System.Object](./)) في C#. |
| [Unlock](./unlock/)() | ينفّذ فك قفل تعبير lock() في C#. استدعِه مباشرةً أو استخدم كائن الحراسة [LockContext](../lockcontext/). |
| [WeakRefAdded](./weakrefadded/)() | يزيد عدّاد المرجع الضعيف. لا ينبغي استدعاؤه مباشرةً؛ بل استخدم المؤشرات الذكية أو ThisProtector. |
| [WeakRefRemoved](./weakrefremoved/)() | ينقص عدّاد المرجع الضعيف. لا ينبغي استدعاؤه مباشرةً؛ بل استخدم المؤشرات الذكية أو ThisProtector. |
| virtual [~Object](./~object/)() | يدمر الكائن. يحرّر جميع هياكل البيانات الداخلية. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ptr](./ptr/) | اسم مستعار لنوع المؤشر الذكي. |
## ملاحظات


بالإضافة إلى الأساليب المتوفرة في فئة C# [System.Object](./)، يتيح أيضًا دعم بعض المفاهيم الخاصة ببيئة الكود المترجم. يشمل ذلك عدّ المرجع المستخدم من قبل فئات المؤشرات الذكية ([System::SmartPtr](../smartptr/)، [System::WeakPtr](../weakptr/)، [System::DynamicWeakPtr](../dynamicweakptr/)) وخدمات أخرى متعلقة بإدارة الذاكرة، التصحيح، إلخ.

كل [Object](./) يحتوي على عدّادين للمرجع: عدّاد المرجع المشترك وعدّاد المرجع الضعيف. يُخزن عدّاد المرجع الضعيف دائمًا في بنية بيانات منفصلة بدلاً من داخل [Object](./) نفسه، مما يسمح للمؤشرات الضعيفة بالاستمرار بعد حذف الكائن المرجعي. يُخزن عدّاد المرجع الذكي إما داخل الكائن نفسه أو في نفس البنية المنفصلة، حسب حالة الماكرو ENABLE_EXTERNAL_REFCOUNT. بشكل افتراضي، يُفعَّل في إصدارات التصحيح ويُعطَّل في إصدارات الإصدار. إذا تم تخزين عدّاد المؤشر الذكي داخل الكائن نفسه، تُنشأ البنية المنفصلة فقط إذا وجدت مؤشرات ضعيفة إلى الكائن. وإلا، تُنشأ جنبًا إلى جنب مع الكائن نفسه.

جميع المؤشرات الذكية تستخدم هذين عدّادي المرجع وتساهم في مجموعة الملكية الوحيدة نفسها.

إذا تم إنشاء فئة فرعية من [Object](./) على المكدس، لا يجوز إنشاء مؤشرات ذكية لها، وإلا سيحدث مشكلة حذف المكدس.

يمكن تخصيص هذا النوع إما على المكدس كنوع قيمة أو على الكومة باستخدام الدالة [System::MakeObject()](../makeobject/). بمجرد تخصيص الكائن، لا تخلط بين هاتين الحالتين أبداً: وجود مؤشرات [SmartPtr](../smartptr/) إلى كائنات مخصصة على المكدس محظور تمامًا.
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
