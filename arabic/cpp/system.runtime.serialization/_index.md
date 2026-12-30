---
title: "نطاق System::Runtime::Serialization"
linktitle: "System::Runtime::Serialization"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام نطاق System::Runtime::Serialization في C++."
type: docs
weight: 6200
url: /ar/cpp/system.runtime.serialization/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [FormatterConverter](./formatterconverter/) | يمثل تنفيذًا أساسيًا لواجهة [System::Runtime::Serialization::IFormatterConverter](./iformatterconverter/). |
| [IFormatterConverter](./iformatterconverter/) | يوفر الاتصال بين نسخة من [System::Runtime::Serialization::SerializationInfo](./serializationinfo/) والفئة التي يوفرها المُنسق والتي تكون الأنسب لتحليل البيانات داخل [System::Runtime::Serialization::SerializationInfo](./serializationinfo/). |
| [ISerializable](./iserializable/) | واجهة كائن يمكن تسلسله. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [SerializationInfo](./serializationinfo/) | يحتوي على مجموعة من الحقول المسماة التي تمثل كائنًا مُسلسلًا. غير مُنفّذ. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [StreamingContext](./streamingcontext/) | فئة وهمية لجعل الفئات المترجمة التي تستخدم StreamingContext تُترجم بنجاح. لا تدير نسخ هذه الفئة عبر [SmartPtr](../system/smartptr/)، يجب تخصيصها على المكدس فقط. |
