---
title: "مساحة الأسماء System::Reflection"
linktitle: "System::Reflection"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام مساحة الأسماء System::Reflection في C++."
type: docs
weight: 5800
url: /ar/cpp/system.reflection/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [Assembly](./assembly/) | [Reflection](./) فئة تصف التجميع. الدعم محدود لأن القواعد تختلف كثيرًا بين C# و C++. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [AssemblyName](./assemblyname/) | يحدد اسم التجميع. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [AssemblyTypeRegistration](./assemblytyperegistration/) | كائن أحادي لتسجيل النوع في التجميع الجاري تنفيذه. |
| [AssemblyTypeRegistrationBase](./assemblytyperegistrationbase/) | النوع الأساسي للكيانات المفردة لتسجيل النوع في التجميع الجاري. |
| [ConstructorInfo](./constructorinfo/) | يوفر الوصول إلى بيانات التعريف الخاصة بالمنشئ. |
| [FieldInfo](./fieldinfo/) | يكتشف سمات الحقل ويوفر الوصول إلى بيانات التعريف الخاصة بالحقل. |
| [MemberInfo](./memberinfo/) | يوفر معلومات الانعكاس عن الأعضاء. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [MethodBase](./methodbase/) | المعلومات الأساسية عن الطريقة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [MethodInfo](./methodinfo/) | يمثل معلومات عن طريقة الفئة. |
| [ParameterInfo](./parameterinfo/) | يكتشف سمات المعامل ويوفر الوصول إلى بيانات التعريف الخاصة بالمعامل. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [PropertyInfo](./propertyinfo/) | يمثل معلومات الخاصية. |
## Enums

| تعداد | الوصف |
| --- | --- |
| [BindingFlags](./bindingflags/) | يحدد الأعضاء وأنماط البحث عن الأنواع والارتباطات. |
| [FieldAttributes](./fieldattributes/) | سمات الحقل المنعكسة. |
| [MemberTypes](./membertypes/) | يحدد كل نوع من الأعضاء. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ReflectionTypeLoadException](./reflectiontypeloadexception/) | [ReflectionTypeLoadException](./reflectiontypeloadexception/) يُرمى بواسطة طريقة Module.GetTypes إذا فشل تحميل أي من الفئات في الوحدة. لا تقم بلف مثيلات فئة [ReflectionTypeLoadException](./reflectiontypeloadexception/) في [System::SmartPtr](../system/smartptr/). |
| [TargetInvocationException](./targetinvocationexception/) | [TargetInvocationException](./targetinvocationexception/) يُرمى بواسطة الطرق المستدعاة عبر الانعكاس. لا تقم بلف مثيلات فئة [TargetInvocationException](./targetinvocationexception/) في [System::SmartPtr](../system/smartptr/). |
