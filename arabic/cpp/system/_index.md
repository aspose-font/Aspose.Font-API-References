---
title: "مساحة الأسماء System"
linktitle: "System"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام مساحة الأسماء System في C++."
type: docs
weight: 2700
url: /ar/cpp/system/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [Activator](./activator/) | يحتوي على طرق لإنشاء أنواع من الكائنات. |
| [AppDomain](./appdomain/) |  |
| [Array](./array/) | الفئة التي تمثل بنية بيانات المصفوفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالتين [System::MakeArray()](./makearray/) و [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [ArrayBase](./arraybase/) | البديل الوهمي لفئة [System.Array](./array/) (الفئة الأساسية المجردة لجميع المصفوفات) قد يتم ملؤه بالوظائف عند الطلب. |
| [ArraySegment](./arraysegment/) | يمثل جزءًا من المصفوفة أحادية البعد. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Attribute](./attribute/) | فئة أساسية للسمات المخصصة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [BitConverter](./bitconverter/) | يحتوي على طرق تقوم بتحويل تسلسل البايتات إلى نوع قيمة والعكس. هذا نوع ثابت لا يقدم خدمات مثيلات. يجب ألا تنشئ مثيلات له بأي وسيلة. |
| [Boolean](./boolean/) | الفئة التي تحتفظ بالأعضاء الثابتة لنوع [System.Boolean](./boolean/) .[Net](../system.net/). |
| [BoxedEnum](./boxedenum/) | يمثل قيمة تعداد مغلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [BoxedValue](./boxedvalue/) | يمثل قيمة مغلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [BoxedValueBase](./boxedvaluebase/) | فئة أساسية تعرف واجهة وتنفذ بعض الأساليب الأساسية للفئة المشتقة التي تمثل قيمة مغلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Buffer](./buffer/) | يحتوي على طرق تتعامل مع مصفوفات البايت الخام. هذا نوع ثابت لا يقدم خدمات مثيلات. يجب ألا تنشئ مثيلات له بأي وسيلة. |
| [Byte](./byte/) | يحتوي على طرق للعمل مع عدد صحيح غير موقع 8‑بت. |
| [Char](./char/) | يوفر طرقًا لمعالجة الأحرف الممثلة كوحدات شفرة UTF-16. هذا نوع ثابت لا يقدم خدمات مثيلات. يجب ألا تنشئ مثيلات له بأي وسيلة. |
| [Comparison](./comparison/) | يمثل مؤشرًا إلى الطريقة التي تقارن كائنين من نفس النوع. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Console](./console/) | يوفر طرقًا لإخراج البيانات إلى تدفق الإخراج القياسي. هذا نوع ثابت لا يقدم خدمات مثيلات. يجب ألا تنشئ مثيلات له بأي وسيلة. |
| [ConsoleOutput](./consoleoutput/) | يمثل تدفق الإخراج القياسي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [DateTime](./datetime/) | يمثل قيمة تاريخ ووقت محددة على استمرارية الزمن. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [DateTimeOffset](./datetimeoffset/) | يحتوي على تاريخ ووقت اليوم بالنسبة إلى الوقت العالمي المنسق. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [DBNull](./dbnull/) | يمثل قيمة غير موجودة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Decimal](./decimal/) | يمثل عددًا عشريًا. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [DefaultBoxedValue](./defaultboxedvalue/) | تنفيذ فئة [BoxedValue](./boxedvalue/). يسمح بتصريح تخصيصات BoxingValue دون تكرار الشيفرة المشتركة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Delegate< ReturnType(ArgumentTypes...)>](./delegate_returntype(argumenttypes...)_/) | يمثل مؤشرًا إلى دالة أو طريقة أو كائن دالة. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [DynamicWeakPtr](./dynamicweakptr/) | فئة المؤشر الذكي التي تتعقب أوضاع المؤشرات للمعاملات القالبية للكائن المخزن وتحدّثها بعد كل إسناد. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [EnumValues](./enumvalues/) | يوفر معلومات وصفية حول ثوابت التعداد لنوع التعداد **E**. |
| [EnumValuesBase](./enumvaluesbase/) | فئة أساسية لفئة تمثل معلومات وصفية لنوع التعداد. |
| [EventArgs](./eventargs/) | الفئة الأساسية للفئات التي تمثل سياقًا يُمرَّر إلى المشتركين في الحدث عندما يتم تشغيل الحدث. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [ExceptionWrapper](./exceptionwrapper/) | قالب يمثل غلافًا للاستثناءات المشتقة من فئة [Exception](./exception/). |
| [FlagsAttribute](./flagsattribute/) | يشير إلى أن التعداد يمكن التعامل معه كحقل بت؛ أي مجموعة من. |
| [Func](./func/) | مفوض دالة. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [GC](./gc/) | يمثل جمع نفايات محاكى يعمل كدالة تجريبية لا تقوم بأي شيء فعليًا. هذا نوع ثابت بدون خدمات مثيل. يجب ألا تنشئ أبدًا مثيلات منه بأي وسيلة. |
| [Guid](./guid/) | يمثل معرفًا فريدًا عالميًا. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [HexConverter](./hexconverter/) |  |
| [IAsyncResult](./iasyncresult/) | يمثل حالة العملية غير المتزامنة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [ICloneable](./icloneable/) | يعرف طريقة تمكّن من استنساخ الكائن - إنشاء نسخة من كائن. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IComparable](./icomparable/) | يعرف طريقة تقارن كائنين. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IConvertible](./iconvertible/) | يعرف طرقًا تحول قيمة النوع المرجعي أو القيمي المنفذ إلى نوع وقت تشغيل اللغة المشتركة الذي له قيمة مكافئة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [ICustomFormatter](./icustomformatter/) | يعرف طريقة تقوم بتنسيق مخصص لتمثيل النص لقيمة يمثلها الكائن المحدد. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IDisposable](./idisposable/) | يعرف طريقة تُحرّر الموارد التي يمتلكها الكائن الحالي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IEquatable](./iequatable/) | يعرف طريقة تحدد مساواة كائنين. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IFormatProvider](./iformatprovider/) | يعرف طريقة توفر معلومات التنسيق. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IFormattable](./iformattable/) | يعرف طريقة تنسق قيمة الكائن الحالي باستخدام سلسلة التنسيق المحددة ومزود التنسيق. |
| [Index](./index/) | يمثل فهرسًا في مجموعة. يمكن أن يكون الفهرس من البداية أو من النهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Int16](./int16/) | يحتوي على طرق للعمل مع عدد صحيح 16‑بت. |
| [Int32](./int32/) | يحتوي على طرق للعمل مع عدد صحيح 32‑بت. |
| [Int64](./int64/) | يحتوي على طرق للعمل مع عدد صحيح 64‑بت. |
| [LockContext](./lockcontext/) | كائن حراسة يطبق عبارة C# lock(). |
| [MarshalByRefObject](./marshalbyrefobject/) | يوفر الوصول إلى الكائنات عبر حدود نطاق التطبيق في التطبيقات التي تدعم التوزيع عن بُعد. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Marvin](./marvin/) |  |
| [Memory](./memory/) | يمثل مقطع ذاكرة قابل للتغيير مدعومًا بمصفوفة. |
| [MulticastDelegate< ReturnType(ArgumentTypes...)>](./multicastdelegate_returntype(argumenttypes...)_/) | يمثل مجموعة من المفوضين. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Nullable](./nullable/) | إعلان مسبق. |
| [NullableUtils](./nullableutils/) | يمثل الفئة الساكنة C# [System.Nullable](./nullable/) (بدون معاملات نوع). لا يمكن استخدام الاسم الأصلي بسبب عدم القدرة على تحميل قوالب الفئات في C++. يدعم نوع قيمة يمكن تعيينه كقيمة فارغة (null). لا يمكن وراثة هذه الفئة. |
| [Object](./object/) | الفئة الأساسية التي تمكّن من استخدام الأساليب المتاحة لفئة [System.Object](./object/) في C#. يجب أن ترث جميع الفئات غير البسيطة المستخدمة في البيئة المترجمة منها. |
| [ObjectExt](./objectext/) | يوفر أساليب ثابتة تحاكي أساليب C# [Object](./object/) المستدعاة للأنواع غير الكائنية في C++ (السلاسل، الأعداد، إلخ). هذه فئة ثابتة لا توفر خدمات مثيلات. يجب ألا تنشئ أبدًا مثيلات منها بأي وسيلة. |
| [ObjectType](./objecttype/) | يوفر أساليب ثابتة تنفّذ getters لأنواع الكائنات. هذه فئة ثابتة لا توفر خدمات مثيلات. يجب ألا تنشئ أبدًا مثيلات منها بأي وسيلة. |
| [OperatingSystem](./operatingsystem/) | يمثل نظام تشغيل معين ويوفر معلومات عنه. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Random](./random/) | يمثل مولد أعداد عشوائية شبه عشوائية. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم أبدًا بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Range](./range/) | يمثل نطاقًا يحتوي على فهرس بداية ونهاية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [ReadOnlyMemory](./readonlymemory/) | يمثل مقطع ذاكرة للقراءة فقط مدعومًا بمصفوفة. |
| [ReadOnlySpan](./readonlyspan/) | إعلان مسبق للاستخدام داخل فئة [Span](./span/). |
| [ScopedCulture](./scopedculture/) | يمثل ثقافة تُستخدم ضمن النطاق. |
| [SequencePosition](./sequenceposition/) | يمثل موضع عنصر في تسلسل. يلف مرجعًا إلى كائن مقطع (عادةً ما يكون محتفظًا به في ReadOnlySequence) وإزاحة عددية داخل ذلك المقطع. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [SmartPtr](./smartptr/) | فئة مؤشر لتغليف الأنواع التي يتم تخصيصها على الكومة. استخدمها لإدارة الذاكرة للفئات التي ترث من [Object](./object/). يتبع هذا النوع من المؤشرات دلالات المؤشر المتسلل. يتم تخزين عداد الإشارة إما داخل [Object](./object/) نفسه أو في بنية عداد مرتبطة بشدة بكيان [Object](./object/). في أي حال، جميع مثيلات [SmartPtr](./smartptr/) تشكل مجموعة ملكية واحدة بغض النظر عن طريقة إنشائها، وهذا يختلف عن سلوك فئة std::shared_ptr. تحويل المؤشر الخام إلى [SmartPtr](./smartptr/) آمن طالما توجد مثيلات أخرى من [SmartPtr](./smartptr/) تحتفظ بمراجع مشتركة إلى نفس الكائن. يمكن أن تكون مثيلة فئة [SmartPtr](./smartptr/) في إحدى حالتين: مؤشر مشترك ومؤشر ضعيف. للحفاظ على بقاء الكائن حيًا، يجب أن يكون عدد المراجع المشتركة له إيجابيًا. يمكن استخدام كل من المؤشرات الضعيفة والمشتركة للوصول إلى الكائن المشار إليه (لإستدعاء الدوال، قراءة أو كتابة الحقول، إلخ)، لكن المؤشرات الضعيفة لا تشارك في عدّ مراجع المؤشر المشترك. يتم حذف [Object](./object/) عندما يتم تدمير آخر مؤشر 'مشترك' من نوع [SmartPtr](./smartptr/) يشير إليه. لذا، تأكد من عدم حدوث ذلك عندما لا توجد مؤشرات [SmartPtr](./smartptr/) مشتركة أخرى إلى الكائن، على سبيل المثال أثناء إنشاء الكائن أو تدميره. استخدم كائنات الحراسة System::Object::ThisProtector (في كود C++) أو السمة CppCTORSelfReference أو CppSelfReference (في كود C# الجاري ترجمته) لإصلاح هذه المشكلة. وبالمثل، تأكد من كسر المراجع الدائرية باستخدام فئة المؤشر [System::WeakPtr](./weakptr/) أو وضع المؤشر [System::SmartPtrMode::Weak](./smartptrmode/) (في كود C++) أو السمة CppWeakPtr (في كود C# الجاري ترجمته). إذا كان كائنان أو أكثر يشيران إلى بعضهما باستخدام مؤشرات 'مشتركة'، فلن يتم حذفها أبدًا. إذا كان يجب تبديل نوع المؤشر (ضعيف أو مشترك) أثناء التشغيل، استخدم طريقة [System::SmartPtr<T>::set_Mode()](./smartptr/set_mode/) أو الفئة [System::DynamicWeakPtr](./dynamicweakptr/). فئة [SmartPtr](./smartptr/) لا تحتوي على أي طرق افتراضية. يجب أن ترثها فقط إذا كنت تنشئ استراتيجية إدارة ذاكرة خاصة بك. هذا النوع هو مؤشر لإدارة حذف كائن آخر. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [SmartPtrInfo](./smartptrinfo/) | فئة خدمة لاختبار وتعديل محتويات [SmartPtr](./smartptr/) دون معرفة النوع النهائي. تُستخدم لجمع القمامة واكتشاف المراجع الدائرية، إلخ. فكر فيها كـ 'مؤشر إلى مؤشر'. لا يمكننا استخدام النوع الأساسي لـ [SmartPtr](./smartptr/) لأنه لا يمتلك أي نوع؛ بدلاً من ذلك، نستخدم فئة 'info' هذه. |
| [Span](./span/) | يمثل منطقة متصلة من الذاكرة العشوائية مشابهة لـ std::span في C++20. |
| [String](./string/) | فئة [String](./string/) تُستخدم عبر المكتبة. هي بديل لـ [System.String](./string/) في C# عند ترجمة الشيفرة. لأسباب تحسين الأداء، لا تُعتبر فئة فرعية من [Object](./object/). يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [StringComparer](./stringcomparer/) | يقارن السلاسل باستخدام أوضاع مقارنة مختلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثيل لهذا النوع على المكدس أو باستخدام العامل new، لأن ذلك سيسبب أخطاءً وقت التشغيل أو أعطالًا في التأكيدات. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كوسيط. |
| [StringHashCompiletime](./stringhashcompiletime/) | فئة مساعدة تُولد قيمة تجزئة من سلسلة C. |
| [TimeSpan](./timespan/) | يمثل فترة زمنية. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبدًا فئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [TimeZone](./timezone/) | يمثل منطقة زمنية. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [TimeZoneInfo](./timezoneinfo/) | يمثل معلومات تصف منطقة زمنية معينة. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [Tuple](./tuple/) | فئة تمثل بنية بيانات tuple. الحد الأقصى لعدد العناصر هو 8. |
| [TupleFactory](./tuplefactory/) | توفر طرقًا ثابتة لإنشاء كائنات tuple. |
| [TypeInfo](./typeinfo/) | يمثل نوعًا معينًا ويوفر معلومات حوله. |
| [Uri](./uri/) | معرف الموارد الموحد. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [UriBuilder](./uribuilder/) | توفر طرقًا لإنشاء وتعديل معرفات الموارد العالمية (URIs). يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [UriParser](./uriparser/) | يُستخدم لتحليل مخطط URI جديد. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](./makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](./smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [UriShim](./urishim/) | فئة خدمة. |
| [ValueTuple](./valuetuple/) | فئة تمثل بنية بيانات [ValueTuple](./valuetuple/). |
| [ValueType](./valuetype/) | الفئة الأساسية لأنواع القيم التي ترث من [Object](./object/) مع تقصير الوراثة لأسباب تتعلق بالأداء. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم الفئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Version](./version/) | يمثل رقم نسخة. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم الفئة [System::SmartPtr](./smartptr/) لإدارة كائنات هذا النوع. |
| [Void](./void/) |  |
| [WeakPtr](./weakptr/) | فئة فرعية من [System::SmartPtr](./smartptr/) التي تضبط نفسها على الوضع الضعيف عند الإنشاء. يرجى ملاحظة أن هذه الفئة لا تضمن بقاء مثيلها في الوضع الضعيف دائمًا لأن الدالة [set_Mode()](./smartptr/set_mode/) لا تزال متاحة. هذا النوع هو مؤشر لإدارة حذف كائنات أخرى. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [WeakReference](./weakreference/) | يمثل مرجعًا ضعيفًا، يشير إلى كائن مع السماح بحذف ذلك الكائن. |
| [WeakReference< T >](./weakreference_t_/) | يمثل مرجعًا ضعيفًا، يشير إلى كائن مع السماح بحذف ذلك الكائن. |
| [WeakReference<>](./weakreference__/) | يمثل مرجعًا ضعيفًا، يشير إلى كائن مع السماح بحذف ذلك الكائن. |
## Enums

| تعداد | الوصف |
| --- | --- |
| [Base64FormattingOptions](./base64formattingoptions/) | تعداد يحتوي على قيم تمثل صيغًا مختلفة للبيانات المشفرة بقاعدة 64. |
| [DateTimeKind](./datetimekind/) | قيم التعداد التي تمثل أنواع التاريخ والوقت. |
| [DayOfWeek](./dayofweek/) | تعداد يمثل يومًا من أيام الأسبوع. |
| [EnvironmentVariableTarget](./environmentvariabletarget/) | يحدد موقع متغير البيئة. |
| [ExceptionArgument](./exceptionargument/) |  |
| [MidpointRounding](./midpointrounding/) | يحدد سلوك دوال التقريب. |
| [PlatformID](./platformid/) | يمثل منصة نظام تشغيل. |
| [SmartPtrMode](./smartptrmode/) | نوع مؤشر [SmartPtr](./smartptr/): ضعيف أو مشترك. يحدد ما إذا كان يتم عد المؤشر عند اتخاذ قرار حذف الكائن أم لا. |
| [StringComparison](./stringcomparison/) | يحدد نمط مقارنة السلاسل. |
| [StringSplitOptions](./stringsplitoptions/) | يحدد سلوك تقسيم السلاسل. |
| [TypeCode](./typecode/) | يمثل نوع كائن. |
| [UriComponents](./uricomponents/) | يمثل مكونات URI. |
| [UriFormat](./uriformat/) | يحدد كيفية هروب الـ URI. |
| [UriHostNameType](./urihostnametype/) | يمثل نوع اسم المضيف. |
| [UriKind](./urikind/) | يمثل أنواع الـ URIs. |
| [UriPartial](./uripartial/) | يمثل أجزاء الـ URI للطريقة [Uri.GetLeftPart](./uri/getleftpart/). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [Action](./action/) | نوع التفويض الذي يشير إلى طرق لا تُعيد قيمة. |
| [AggregateException](./aggregateexception/) |  |
| [ArgumentException](./argumentexception/) |  |
| [ArgumentOutOfRangeException](./argumentoutofrangeexception/) |  |
| [ArrayPtr](./arrayptr/) | اسم مستعار لنوع 'مؤشر إلى مصفوفة'. |
| [AsyncCallback](./asynccallback/) | نوع تفويض يمثل طريقة تُستدعى عند اكتمال العملية غير المتزامنة. |
| [BadImageFormatException](./badimageformatexception/) | الاستثناء الذي يُرمى عندما تكون صورة ملف مكتبة الارتباط الديناميكي (DLL) أو برنامج تنفيذي غير صالحة. لا تقم أبداً بلف مثيلات الفئة [BadImageFormatException](./badimageformatexception/) داخل [System::SmartPtr](./smartptr/). |
| [ByteArrayPtr](./bytearrayptr/) | اسم مستعار لكائن مؤشر ذكي يشير إلى مصفوفة من أعداد صحيحة غير موقعة 8‑بت. |
| [Converter](./converter/) | يمثل مؤشرًا إلى الكيان القابل للاستدعاء الذي يقبل وسيطًا واحدًا من نوع **TInput** ويعيد قيمة من نوع **TOutput**. |
| [DecoderFallbackBufferPtr](./decoderfallbackbufferptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::DecoderFallbackBuffer](../system.text/decoderfallbackbuffer/). |
| [DecoderFallbackPtr](./decoderfallbackptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::DecoderFallback](../system.text/decoderfallback/). |
| [DecoderPtr](./decoderptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::Decoder](../system.text/decoder/). |
| [DecoderReplacementFallbackPtr](./decoderreplacementfallbackptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::DecoderReplacementFallback](../system.text/decoderreplacementfallback/). |
| [DirectoryInfoPtr](./directoryinfoptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::IO::DirectoryInfo](../system.io/directoryinfo/). |
| [EncoderFallbackBufferPtr](./encoderfallbackbufferptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::EncoderFallbackBuffer](../system.text/encoderfallbackbuffer/). |
| [EncoderFallbackPtr](./encoderfallbackptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::EncoderFallback](../system.text/encoderfallback/). |
| [EncoderPtr](./encoderptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::Encoder](../system.text/encoder/). |
| [EncoderReplacementFallbackBufferPtr](./encoderreplacementfallbackbufferptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::EncoderReplacementFallbackBuffer](../system.text/encoderreplacementfallbackbuffer/). |
| [EncoderReplacementFallbackPtr](./encoderreplacementfallbackptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::EncoderReplacementFallback](../system.text/encoderreplacementfallback/). |
| [EncodingInfoPtr](./encodinginfoptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::EncodingInfo](../system.text/encodinginfo/). |
| [EncodingPtr](./encodingptr/) | اسم مستعار لمؤشر ذكي يشير إلى مثيل من الفئة [System::Text::Encoding](../system.text/encoding/). |
| [Event](./event/) | يمثل حدثًا - آلية يتم من خلالها إبلاغ المشتركين بحدوث شيء ذي اهتمام عبر استدعاء تفويض. |
| [EventArgsPtr](./eventargsptr/) | مؤشر مشترك إلى مثيل من الفئة [EventArgs](./eventargs/). |
| [EventHandler](./eventhandler/) | يمثل طريقة تتفاعل مع الحدث وتعالجه. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](./smartptr/) لإدارة كائنات من هذا النوع. |
| [Exception](./exception/) | الاسم المستعار لاستخدامه بدلاً من Details::Exception. |
| [ExceptionPtr](./exceptionptr/) | اسم نوع مستعار يستخدمه أغلفة الاستثناءات. |
| [FileInfoPtr](./fileinfoptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::FileInfo](../system.io/fileinfo/). |
| [FileStreamPtr](./filestreamptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::FileStream](../system.io/filestream/). |
| [FileSystemInfoPtr](./filesysteminfoptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::FileSystemInfo](../system.io/filesysteminfo/). |
| [FunctionPtr](./functionptr/) | اسم مستعار لنوع الدالة مع اتفاقية الاستدعاء الافتراضية. |
| [Held](./held/) |  |
| [IAsyncResultPtr](./iasyncresultptr/) | مؤشر مشترك إلى [IAsyncResult](./iasyncresult/). |
| [IFormatProviderPtr](./iformatproviderptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IFormatProvider](./iformatprovider/). |
| [MakeConstRef_t](./makeconstref_t/) | نوع مساعد لـ [MakeConstRef](./makeconstref/) المعدل. |
| [MemoryStreamPtr](./memorystreamptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::MemoryStream](../system.io/memorystream/). |
| [Predicate](./predicate/) | يمثل مؤشرًا إلى دالة شرطية - كيانًا قابلًا للاستدعاء يقبل وسيطًا واحدًا ويعيد قيمة منطقية. |
| [RTaskPtr](./rtaskptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::Threading::Tasks::ResultTask](../system.threading.tasks/resulttask/). |
| [SharedPtr](./sharedptr/) | اسم مستعار لمؤشر ذكي يُستخدم على نطاق واسع في المكتبة. |
| [StreamPtr](./streamptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::Stream](../system.io/stream/). |
| [StreamReaderPtr](./streamreaderptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::StreamReader](../system.io/streamreader/). |
| [StreamWriterPtr](./streamwriterptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::IO::StreamWriter](../system.io/streamwriter/). |
| [StringComparerPtr](./stringcomparerptr/) | اسم مستعار لمؤشر مشترك إلى نسخة من الفئة [StringComparer](./stringcomparer/). |
| [TaskPtr](./taskptr/) | اسم مستعار لمؤشر ذكي يشير إلى نسخة من الفئة [System::Threading::Tasks::Task](../system.threading.tasks/task/). |
| [TimeZoneInfoPtr](./timezoneinfoptr/) | اسم مستعار لمؤشر مشترك إلى نسخة من الفئة [TimeZoneInfo](./timezoneinfo/). |
| [TimeZonePtr](./timezoneptr/) | مؤشر مشترك إلى نسخة من الفئة [TimeZone](./timezone/). |
## Functions

| دالة | الوصف |
| --- | --- |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Build | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| BuildArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| BuildObject | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Cast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_بدون_استثناء | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_قابل_للعد_إلى | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_قابل_للعد_إلى | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| CastEnumeratorTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_مفحوص | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| قارن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| قارن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_مؤشر_ثابت | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ثابت | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| CovariantCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| افتراضي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| افتراضي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تجاهل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| نفذ_محاولة_وأخيراً | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| نفذ_محاولة_وأخيراً | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| نفذ_محاولة_وأخيراً | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_مؤشر_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي_بدون_استثناء | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي_بدون_استثناء | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي_بدون_استثناء | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_ديناميكي_مصفوفة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تعداد_احصل_على_الاسم | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تعداد_احصل_على_الاسم | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| يساوي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| يساوي< double, double > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| يساوي< float, float > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تحويل_صريح | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| فرض_تحويل_ثابت | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| لكل_عضو_GVName | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| مساوي_G | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_المؤشر | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_رمز_التجزئة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_رمز_التجزئة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_رمز_التجزئة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_رمز_التجزئة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| احصل_على_رمز_التجزئة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| أكبر | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| تهيئة الكائن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| اختبار مع معلمات | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| اختبار vp | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل تم تعريف معلومات ميتا للعددية | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل تم تعريف معلومات ميتا للعددية | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل لا نهائي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل ليس رقم | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل سالب اللانهاية | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| IsNull | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل موجب اللانهاية | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| هل زوجي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| التكرار على | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| أقل أو يساوي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| أقل من | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء مصفوفة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء مصفوفة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء مصفوفة | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء غير متزامن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء غير متزامن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء كائن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء كائن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء حارس النطاق | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء مؤشر مشترك | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء مؤشر مشترك | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء زوجي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء قيمة غير متزامن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء قيمة غير متزامن | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| MakeWeakPtr | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| MakeWeakPtr | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء قائمة قابلة للإنتاج | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| إنشاء عداد الإنتاج | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| نسخ عضوي | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ObjectType::GetType< System::DateTime > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ObjectType::GetType< System::String > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator* | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator/ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| SafeInvoke | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Set | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| static_pointer_cast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCastArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCastArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| TieTuple | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| With | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| With | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
