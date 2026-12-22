---
title: "مساحة الاسم System::Threading"
linktitle: "System::Threading"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام مساحة الاسم System::Threading في C++."
type: docs
weight: 8100
url: /ar/cpp/system.threading/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [AutoResetEvent](./autoresetevent/) | [Event](../system/event/) لإخطار الخيط المنتظر الذي يعيد ضبط نفسه تلقائيًا. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Barrier](./barrier/) | يُمكّن عدة خيوط من المزامنة عند حد المرحلة. يجب إنشاء كائنات هذه الفئة فقط باستخدام [System::MakeObject()](../system/makeobject/). |
| [CancellationToken](./cancellationtoken/) | ينشر إشعارًا بأن العمليات يجب إلغاؤها. توفر هذه الفئة آلية للإلغاء التعاوني بين الخيوط، مما يسمح لخيط واحد بإخطار الخيوط الأخرى بأن العملية يجب إلغاؤها. |
| [CancellationTokenRegistration](./cancellationtokenregistration/) | يمثل تسجيلًا لاستدعاء رد نداء رمز الإلغاء. |
| [CancellationTokenSource](./cancellationtokensource/) | مصدر رمز إلغاء يمكن استخدامه لإطلاق إشعارات الإلغاء. |
| [CountdownEvent](./countdownevent/) | يُحجب المنتظرين حتى يصل عدده إلى الصفر. يجب إنشاء كائنات هذه الفئة فقط باستخدام [System::MakeObject()](../system/makeobject/). |
| [EventWaitHandle](./eventwaithandle/) | [Event](../system/event/) يمكن إرساله إلى الخيط المنتظر. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [Interlocked](./interlocked/) | يوفر API للعمليات الآمنة عبر الخيوط. هذا نوع ثابت لا يقدم خدمات مثيل. لا يجب عليك أبداً إنشاء مثيلات له بأي وسيلة. |
| [ManualResetEvent](./manualresetevent/) | [Event](../system/event/) لإشعار الخيط المنتظر الذي لا يعيد الضبط تلقائيًا. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [ManualResetEventSlim](./manualreseteventslim/) | حدث إعادة ضبط يدوي خفيف الوزن يدور لفترة قصيرة قبل الرجوع إلى الانتظار في النواة. يجب إنشاء كائنات هذه الفئة فقط باستخدام [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء مثيلات على المكدس أو عبر عامل new. |
| [Monitor](./monitor/) | الفئة [Monitor](./monitor/) توفر آلية تُزامن الوصول إلى الكائنات. |
| [Mutex](./mutex/) | [Mutex](./mutex/) تنفيذ. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [Semaphore](./semaphore/) | [Semaphore](./semaphore/) تنفيذ. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [SynchronizationContext](./synchronizationcontext/) | يوفر الوظيفة الأساسية لنشر سياق المزامنة عبر عمليات المزامنة المختلفة. |
| [Thread](./thread/) | [Thread](./thread/) تنفيذ. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [ThreadPool](./threadpool/) | [Thread](./thread/) pool API يسمح بدفع الوظائف إلى الطابور لتُقرأ بواسطة مجموعة من خيوط العاملين. هذا نوع ثابت لا يقدم خدمات مثيل. لا يجب عليك أبداً إنشاء مثيلات له بأي وسيلة. |
| [ThreadPoolImpl](./threadpoolimpl/) | بيانات داخلية لمجمع [Thread](./thread/). هذا نوع مفرد (singleton) مع إدارة الذاكرة تتم عبر دوال الوصول. لا يجب عليك أبداً إنشاء مثيلات له مباشرة. |
| [Timer](./timer/) | [Timer](./timer/) فئة تُنفّذ عنصر وظيفة في خيط منفصل بعد التأخير. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
| [TimerQueue](./timerqueue/) | طابور يدير كائنات [Timer](./timer/). هذه مجرد تنفيذ. كائنات [Timer](./timer/) تسجل نفسها هناك تلقائيًا، لا تحتاج للقيام بذلك لاستخدامها - استخدم API فئة [Timer](./timer/) بدلاً من ذلك. هذا نوع مفرد (singleton) مع إدارة الذاكرة تتم عبر دوال الوصول. لا يجب عليك أبداً إنشاء مثيلات له مباشرة. |
| [WaitHandle](./waithandle/) | فئة أساسية للبدء الانتظار. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثيل لهذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كوسيط. |
## Enums

| تعداد | الوصف |
| --- | --- |
| [ApartmentState](./apartmentstate/) | يضبط حالة الـ apartment للخيط. |
| [EventResetMode](./eventresetmode/) | يشير إلى كيفية إعادة ضبط حالة الحدث. |
| [ThreadState](./threadstate/) | حالة الخيط. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ParameterizedThreadStart](./parameterizedthreadstart/) | دالة [Thread](./thread/) ذات معلمة واحدة. |
| [SendOrPostCallback](./sendorpostcallback/) |  |
| [ThreadStart](./threadstart/) | دالة [Thread](./thread/) بدون معلمات. |
| [TimerCallback](./timercallback/) | دالة رد نداء (callback) تُستدعى بواسطة المؤقت. |
| [wait_handle_t](./wait_handle_t/) | نوع المقبض. |
| [WaitCallback](./waitcallback/) | عنصر رد نداء يُنفّذ بمجرد توفر مساحة. |
