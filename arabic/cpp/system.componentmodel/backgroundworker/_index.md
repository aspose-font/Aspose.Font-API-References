---
title: "فئة System::ComponentModel::BackgroundWorker"
linktitle: "BackgroundWorker"
second_title: "Aspose.Font لـ C++"
description: "فئة System::ComponentModel::BackgroundWorker. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيسبب أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 200
url: /ar/cpp/system.componentmodel/backgroundworker/
---
## BackgroundWorker class


يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيسبب أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class BackgroundWorker : public System::ComponentModel::Component
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [BackgroundWorker](./backgroundworker/)() | معلومات RTTI. |
| [get_WorkerReportsProgress](./get_workerreportsprogress/)() const | يحصل على قيمة تشير إلى ما إذا كان [System::ComponentModel::BackgroundWorker](./) يمكنه الإبلاغ عن تحديثات التقدم. |
| [ReportProgress](./reportprogress/)(int) | يُطلق حدث [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/). |
| [ReportProgress](./reportprogress/)(int, const System::SharedPtr\<System::Object\>\&) | يُطلق حدث [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) مع كائن userState. |
| [RunWorkerAsync](./runworkerasync/)() | يبدأ تنفيذ عملية خلفية. |
| [RunWorkerAsync](./runworkerasync/)(const System::SharedPtr\<System::Object\>\&) | يبدأ تنفيذ عملية خلفية. |
| [set_WorkerReportsProgress](./set_workerreportsprogress/)(bool) | يضبط قيمة تشير إلى ما إذا كان [System::ComponentModel::BackgroundWorker](./) يمكنه الإبلاغ عن تحديثات التقدم. |
| [~BackgroundWorker](./~backgroundworker/)() | المدمر. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [DoWork](./dowork/) | يحدث عندما يتم استدعاء [System::ComponentModel::BackgroundWorker::RunWorkerAsync](./runworkerasync/). |
| [ProgressChanged](./progresschanged/) | يحدث عندما يتم استدعاء [System::ComponentModel::BackgroundWorker::ReportProgress(int)](./reportprogress/). |
| [RunWorkerCompleted](./runworkercompleted/) | يحدث عندما تنتهي العملية الخلفية، أو يتم إلغاؤها، أو تُثير استثناءً. |
## انظر أيضًا

* Class [Component](../component/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
