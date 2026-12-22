---
title: "System::TypeInfo فئة"
linktitle: "TypeInfo"
second_title: "Aspose.Font لـ C++"
description: "System::TypeInfo فئة. يمثل نوعًا معينًا ويقدم معلومات عنه في C++."
type: docs
weight: 7500
url: /ar/cpp/system/typeinfo/
---
## TypeInfo class


يمثل نوعًا معينًا ويوفر معلومات حوله.

```cpp
class TypeInfo
```

## Nested classes

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddAttribute](./addattribute/)(const ObjectPtr\&) | يضيف السمة المحددة إلى قائمة سمات النوع. |
| [AddDefaultConstructor](./adddefaultconstructor/)() | يضبط المنشئ الافتراضي للنوع T. |
| [AddDefaultConstructor](./adddefaultconstructor/)(DefaultConstructor) | يضبط المنشئ الافتراضي بواسطة الدالة الكائنية التي تنشئ نسخة من الفئة. |
| [AddMember](./addmember/)(const SharedPtr\<System::Reflection::MemberInfo\>\&) | يضيف العضو المحدد إلى قائمة أعضاء النوع. |
| [AddMethod](./addmethod/)(const SharedPtr\<System::Reflection::MethodInfo\>\&) | يضيف طريقة إلى قائمة طرق النوع. |
| static [BoxedValueType](./boxedvaluetype/)() | يوفر بنية [TypeInfo](./) فريدة لنوع [BoxedValue](./boxedvalue/) لتُشاركها عدة فئات Boxed*. |
| [Equals](./equals/)(const TypeInfo\&) const |  |
| [Equals](./equals/)() const | يحدد ما إذا كان النوع الحالي يساوي النوع المحدد. |
| [get_Assembly](./get_assembly/)() const | غير مُنفَّذ. يُرجع مؤشرًا إلى التجميع الذي تم فيه إعلان النوع الممثَّل بواسطة الكائن الحالي. |
| [get_AssemblyQualifiedName](./get_assemblyqualifiedname/)() const | غير مُنفَّذ. يُرجع الاسم المؤهل بالكامل بما في ذلك اسم التجميع للنوع الممثَّل بواسطة الكائن الحالي. |
| [get_BaseType](./get_basetype/)() const | يعيد موصّف النوع الأساسي. |
| [get_ContainsGenericParameters](./get_containsgenericparameters/)() const | يحصل على قيمة تشير إلى ما إذا كان كائن النوع الحالي يحتوي على معلمات نوع لم يتم استبدالها بأنواع محددة. |
| [get_DeclaredMember](./get_declaredmember/)(const String\&) const | يحصل على قائمة بالأعضاء ذات الاسم المحدد. |
| [get_FullName](./get_fullname/)() const | يعيد الاسم المؤهل بالكامل (بدون اسم التجميع) للنوع الممثّل بواسطة الكائن الحالي. |
| [get_GenericTypeArguments](./get_generictypearguments/)() const | يحصل على مصفوفة من معاملات النوع العامة لهذا النوع. |
| [get_IsAbstract](./get_isabstract/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع مجردًا ويجب تجاوزه. |
| [get_IsArray](./get_isarray/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع مصفوفة. |
| [get_IsClass](./get_isclass/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع فئة أو مندوبًا؛ أي ليس نوع قيمة أو واجهة. |
| [get_IsEnum](./get_isenum/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع الحالي يمثل تعدادًا. |
| [get_IsGenericType](./get_isgenerictype/)() const |  |
| [get_IsGenericTypeDefinition](./get_isgenerictypedefinition/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع الحالي يمثل تعريف نوع عام يمكن بناء أنواع عامة أخرى منه. |
| [get_IsInterface](./get_isinterface/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع واجهة؛ أي ليس فئة أو نوع قيمة. |
| [get_IsPublic](./get_ispublic/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع عامًا. |
| [get_IsSealed](./get_issealed/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع مُعلَنًا كختم. |
| [get_IsValueType](./get_isvaluetype/)() const | يحصل على قيمة تشير إلى ما إذا كان النوع نوع قيمة. |
| [get_IsVisible](./get_isvisible/)() const | يحصل على قيمة تشير إلى ما إذا كان يمكن الوصول إلى النوع بواسطة الشيفرة خارج التجميع. |
| [get_Name](./get_name/)() const | يعيد اسم النوع الممثّل بواسطة الكائن الحالي. |
| [get_Namespace](./get_namespace/)() const | يحصل على مساحة الاسم للنوع. |
| [GetConstructor](./getconstructor/)(const ArrayPtr\<TypeInfo\>\&) const | يبحث عن مُنشئ نسخة عام تكون معاييره مطابقة للأنواع في المصفوفة المحددة. |
| [GetConstructors](./getconstructors/)(System::Reflection::BindingFlags) const | يبحث عن المُنشئات المعرفة للنوع الحالي، باستخدام BindingFlags المحددة. |
| [GetConstructors](./getconstructors/)() const | يعيد جميع المُنشئات العامة المعرفة للنوع الحالي. |
| [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&) const | يبحث عن السمة المخصصة المطبقة التي لها النوع المحدد والمطبقة على النوع الممثّل بواسطة الكائن الحالي. |
| [GetCustomAttributes](./getcustomattributes/)() const | يعيد مصفوفة تحتوي على كائنات تمثل جميع السمات المخصصة المطبقة على النوع. |
| [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&, bool) const | يعيد مصفوفة تحتوي على كائنات تمثل السمات المحددة المطبقة على النوع. |
| [GetElementType](./getelementtype/)() const | غير مُنفّذ. |
| [GetField](./getfield/)(const System::String\&, System::Reflection::BindingFlags) const | يبحث عن الحقل المحدد، باستخدام قيود الربط المحددة. |
| [GetFields](./getfields/)(System::Reflection::BindingFlags) const | يبحث عن الحقول المعرفة للنوع الحالي، باستخدام قيود الربط المحددة. |
| [GetGenericArguments](./getgenericarguments/)() const | يحصل على مصفوفة من معاملات النوع العامة لهذا النوع. |
| [GetHashCode](./gethashcode/)() const | يعيد رمز تجزئة مرتبط بهذه المثيلة. |
| [GetInterfaces](./getinterfaces/)() const | يحصل على جميع الواجهات التي تم تنفيذها أو وراثتها بواسطة النوع الحالي. |
| [GetMember](./getmember/)(const String\&) const | يحصل على قائمة بالأعضاء ذات الاسم المحدد. |
| [GetMethod](./getmethod/)(const String\&) const | يحصل على الطريقة ذات الاسم المحدد. |
| [GetMethods](./getmethods/)(System::Reflection::BindingFlags) const | يبحث عن الطرق المعرفة للنوع الحالي، باستخدام قيود الربط المحددة. |
| [GetMethods](./getmethods/)() const | يعيد جميع الطرق العامة للنوع الحالي. |
| [GetProperties](./getproperties/)() const | يعيد جميع الخصائص العامة للنوع الحالي. |
| [GetProperties](./getproperties/)(System::Reflection::BindingFlags) const | يبحث عن الخصائص للنوع الحالي، باستخدام قيود الربط المحددة. |
| [GetTemplParamType](./gettemplparamtype/)() const | يحصل على موصّف نوع معامل القالب. |
| [Hash](./hash/)() const | يعيد قيمة تجزئة مرتبطة بالنوع الممثّل بواسطة الكائن الحالي. |
| [IsAssignableFrom](./isassignablefrom/)(const TypeInfo\&) const | يحدد ما إذا كان يمكن تعيين مثيل لنوع محدد إلى متغيّر من النوع الحالي. |
| [IsDefined](./isdefined/)(const TypeInfo\&, bool) const | غير مُنفّذ. يوضح ما إذا كان يتم تطبيق سمة أو أكثر من النوع المحدد أو من أنواعه المشتقة على هذا العضو. |
| [IsInstanceOfType](./isinstanceoftype/)(const SharedPtr\<Object\>\&) const | يحدد ما إذا كان الكائن المحدد مثيلًا للنوع الحالي. |
| [IsSubclassOf](./issubclassof/)(const TypeInfo\&) const | يحدد ما إذا كان النوع الممثّل بواسطة الكائن الحالي فئة فرعية للفئة المحددة. |
| [operator!=](./operator!=/)(const TypeInfo\&) const | يحدد ما إذا كان الكائنان [TypeInfo](./) الحالي والمحدد غير متساويين. |
| [operator!=](./operator!=/)(std::nullptr_t) const | يحدد ما إذا كان كائن [TypeInfo](./) الحالي ليس كائنًا فارغًا، أي أنه يمثل نوعًا ما. |
| [operator==](./operator==/)(const TypeInfo\&) const | يحدد ما إذا كان الكائنان [TypeInfo](./) الحالي والمحدد متساويين. |
| [operator==](./operator==/)(std::nullptr_t) const | يحدد ما إذا كان كائن [TypeInfo](./) الحالي كائنًا فارغًا، أي لا يمثل أي نوع. |
| [reset](./reset/)() | يضبط [TypeInfo](./) إلى فارغ. |
| [set_IsPublic](./set_ispublic/)(bool) | يضبط علامة العامة. |
| [set_IsValueType](./set_isvaluetype/)(bool) | يضبط قيمة تشير إلى ما إذا كان النوع نوع قيمة. |
| [SetBaseType](./setbasetype/)(GetTypeInfoFunPtr) | يضبط موصّف النوع الأساسي. |
| [SetTemplParamType](./settemplparamtype/)(const TypeInfo\&) | يضبط موصّف نوع معامل القالب. |
| static [StringHash](./stringhash/)(const char_t *) | يحسب التجزئة للسلسلة المحددة. |
| [ToString](./tostring/)() const | يعيد سلسلة تحتوي على اسم النوع الممثّل بواسطة الكائن الحالي. |
| static [Type](./type/)() | يعيد كائن [TypeInfo](./) يمثل فئة [TypeInfo](./). |
| [TypeInfo](./typeinfo/)() | المنشئ الافتراضي (لم يتم تعيين نوع). |
| [TypeInfo](./typeinfo/)(std::nullptr_t) | منشئ كائن فارغ (لم يتم تعيين نوع). |
| [TypeInfo](./typeinfo/)(const char_t *) | منشئ. |
| [TypeInfo](./typeinfo/)(const char_t *, uint32_t) | منشئ. |
| [TypeInfo](./typeinfo/)(const std::type_info\&) | منشئ. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [EmptyType](./emptytype/) | ثابت يمثل قائمة فارغة من [TypeInfo](./). |
| static [EmptyTypes](./emptytypes/) | ثابت يمثل قائمة فارغة من [TypeInfo](./). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [DefaultConstructor](./defaultconstructor/) | مؤشر دالة لإنشاء النوع. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
