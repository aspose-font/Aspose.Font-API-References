---
title: "فئة System::ObjectExt"
linktitle: "ObjectExt"
second_title: "Aspose.Font لـ C++"
description: "فئة System::ObjectExt. توفر طرقًا ثابتة تحاكي طرق C# Object التي تُستدعى للأنواع غير الكائن في C++ (السلاسل، الأعداد، إلخ). هذا نوع ثابت لا يحتوي على خدمات مثيل. يجب ألا تنشئ أي مثيلات له بأي وسيلة في C++."
type: docs
weight: 5500
url: /ar/cpp/system/objectext/
---
## ObjectExt class


توفر طرقًا ثابتة تحاكي طرق C# [Object](../object/) التي تُستدعى للأنواع غير الكائن في C++ (السلاسل، الأعداد، إلخ). هذا نوع ثابت لا يحتوي على خدمات مثيل. يجب ألا تنشئ أي مثيلات له بأي وسيلة.

```cpp
class ObjectExt : public System::ObjectType
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [ArrayInitializerCast](./arrayinitializercast/)(From ...) | يحوّل القيم الأساسية للمصفوفة (التي يقوم C# بتحويلها ضمنيًا لكن C++ يبدو أنه لا يفعل ذلك). |
| static [Box](./box/)(const T\&) | يُغلف الأنواع القيمية للتحويل إلى [Object](../object/). تنفيذ لأنواع enum. |
| static [Box](./box/)(const T\&) | يُغلف الأنواع القيمية للتحويل إلى [Object](../object/). تنفيذ للأنواع غير enum. |
| static [Box](./box/)(const T\&) | يُغلف الأنواع [Nullable](../nullable/) للتحويل إلى [Object](../object/). |
| static [Box](./box/)(const String\&) | يُغلف قيم السلاسل. |
| static [BoxEnum](./boxenum/)(T) | يُغلف أنواع enum لتُنشر كـ [Object](../object/). |
| static [CastToIList](./casttoilist/)(const SmartPtr\<Object\>\&) |  |
| static [Coalesce](./coalesce/)(T0, T1) | تنفيذ ترجمة المشغل '??' للأنواع غير القابلة للـ null. |
| static [Coalesce](./coalesce/)(System::Nullable\<T0\>, T1) | تنفيذ ترجمة المشغل '??' للأنواع القابلة للـ null. |
| static [CoalesceAssign](./coalesceassign/)(T0\&, T1) | تنفيذ ترجمة عامل '??='. |
| static [CoalesceInternal](./coalesceinternal/)(RT1, F) | تنفيذ ترجمة عامل '??' للأنواع غير القابلة للعدم. تحميل زائد للحالة إذا كان RT2 قابلًا للتحويل إلى RT1. |
| static [CoalesceVoid](./coalescevoid/)(T0, T1) | تنفيذ عامل '??' في الحالة عندما يُعيد الجزء الأيمن void (مثلاً يرمي استثناءً). |
| static [Equals](./equals/)(const T\&, const T2\&) |  |
| static [Equals](./equals/)(const T\&, const T2\&) | بديل لاستدعاءات C# [Object.Equals](../object/equals/) يعمل لأي نوع في C++. تحميل زائد لأنواع المؤشرات الذكية. |
| static [Equals](./equals/)(T, const T2\&) | بديل لاستدعاءات C# [Object.Equals](../object/equals/) يعمل لأي نوع في C++. تحميل زائد لأنواع البنى. |
| static [Equals](./equals/)(const T\&, const T2\&) | بديل لاستدعاءات C# [Object.Equals](../object/equals/) يعمل لأي نوع في C++. تحميل زائد للأنواع الأولية. |
| static [Equals](./equals/)(const char_t(&), String) | بديل لاستدعاءات C# [Object.Equals](../object/equals/) يعمل لأي نوع في C++. تحميل زائد للثوابت النصية مع مقارنة النصوص. |
| static [Equals](./equals/)(const System::String\&, const System::String\&) | [Object.Equals](../object/equals/) لـ [System.String](../string/). |
| static [Equals](./equals/)(const float\&, const float\&) | يحاكي مقارنة النقطة العائمة بأسلوب C# حيث تُعتبر قيمتا NaN متساويتين رغم أن معيار IEC 60559:1989 يحدد أن NaN لا يساوي أي قيمة، بما في ذلك NaN. |
| static [Equals](./equals/)(const double\&, const double\&) | يحاكي مقارنة النقطة العائمة بأسلوب C# حيث تُعتبر قيمتا NaN متساويتين رغم أن معيار IEC 60559:1989 يحدد أن NaN لا يساوي أي قيمة، بما في ذلك NaN. |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [GetHashCode](./gethashcode/)(const T\&) | يُنفّذ استدعاءات [GetHashCode()](./gethashcode/); يعمل على كل من فروع [Object](../object/) والأنواع غير المرتبطة. |
| static [Is](./is/)(const T\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القابلة للتعبئة (القيمية) وهو ما يعني أنها كذلك. |
| static [Is](./is/)(const U\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع المؤشرات محسّن للفئات 'final'. |
| static [Is](./is/)(const U\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع المؤشرات. |
| static [Is](./is/)(const Object\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القيمية. |
| static [Is](./is/)(const Object\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع غير القابلة للتحويل. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع المؤشرات. |
| static [Is](./is/)(const ExceptionWrapper\<U\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع غلاف الاستثناء. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القابلة للعدم. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القابلة للتعبئة مع تعريف عامل ==. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القابلة للتعبئة بدون تعريف عامل ==. |
| static [Is](./is/)(const SmartPtr\<V\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص للأنواع القيمية المعبأة إلى الواجهات. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع التعداد. |
| static [Is](./is/)(const WeakPtr\<U\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لأنواع التعداد مقابل المؤشرات الضعيفة. |
| static [Is](./is/)(const Nullable\<U\>\&) | يُنفّذ ترجمة عامل 'is'. تخصيص لنوع [Nullable](../nullable/). |
| static [Is](./is/)(const char16_t *) | يُنفّذ ترجمة عامل 'is'. تخصيص للثابت النصي. |
| static [Is](./is/)(int32_t) | يُنفّذ ترجمة عامل 'is'. تخصيص للثابت العددي. |
| static [IsBoxedValue](./isboxedvalue/)(const SmartPtr\<Object\>\&) | يتحقق مما إذا كان الكائن قيمةً معبأة. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | يقوم بتحويل [Object](../object/) إلى نوع غير معروف، مع معالجة كل من نوع المؤشر الذكي وحالات القيمة المعبأة. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | يقوم بتحويل [Object](../object/) إلى نوع غير معروف، مع معالجة كل من نوع المؤشر الذكي وحالات القيمة المعبأة. |
| static [ToString](./tostring/)(const char_t *) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(const Nullable\<T\>\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(const T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(const T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(T\&&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(const T\&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [ToString](./tostring/)(T\&&) | بديل لطريقة C# ToString لتعمل على أي نوع C++. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | يفك تغليف الأنواع القيمية بعد التحويل إلى [Object](../object/). تنفيذ لأنواع التعداد. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | يفك تغليف الأنواع القيمية بعد التحويل إلى [Object](../object/). تنفيذ للأنواع غير التعداد وغير القابلة للفرغ. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | يفك تغليف الأنواع القيمية بعد التحويل إلى [Object](../object/). تنفيذ للأنواع غير التعداد وغير القابلة للفرغ. |
| static [Unbox](./unbox/)(E) | يفك تغليف أنواع التعداد إلى عدد صحيح. |
| static [Unbox](./unbox/)(E) | يقوم بتحويل أنواع التعداد. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | يفك تغليف قيم السلسلة. |
| static [UnboxStringSafe](./unboxstringsafe/)(const SmartPtr\<Object\>\&) | يفك تغليف السلسلة من قيمة معبأة. |
| static [UnboxToNullable](./unboxtonullable/)(const SmartPtr\<Object\>\&, bool) | يفك تغليف الكائن إلى نوع قابل للفرغ. |
| static [UnknownIsNull](./unknownisnull/)(T) | يتحقق مما إذا كان كائن النوع غير المعروف هو nullptr. تحميل زائد للأنواع غير العددية. |
| static [UnknownIsNull](./unknownisnull/)(T) | يتحقق مما إذا كان كائن النوع غير المعروف هو nullptr. تحميل زائد للأنواع العددية. |
| static [UnknownToObject](./unknowntoobject/)(T) | يقوم بتحويل النوع غير المعروف إلى [Object](../object/)، مع معالجة كل من نوع المؤشر الذكي وحالات النوع القيمي. |
| static [UnknownToObject](./unknowntoobject/)(const T\&) | يقوم بتحويل النوع غير المعروف إلى [Object](../object/)، مع معالجة كل من نوع المؤشر الذكي وحالات النوع القيمي. |
## انظر أيضًا

* Class [ObjectType](../objecttype/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
