---
title: "فئة System::IAsyncResult"
linktitle: "IAsyncResult"
second_title: "Aspose.Font لـ C++"
description: "فئة System::IAsyncResult. تمثل حالة العملية غير المتزامنة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 3400
url: /ar/cpp/system/iasyncresult/
---
## IAsyncResult class


تمثل حالة العملية غير المتزامنة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبدًا بإنشاء مثال لهذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
class IAsyncResult : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_AsyncState](./get_asyncstate/)() | يعيد كائنًا يحتوي على معلومات حول العملية غير المتزامنة. |
| virtual [get_AsyncWaitHandle](./get_asyncwaithandle/)() | يعيد مثالًا من فئة WaitHandle يمكن استخدامه للانتظار حتى إكمال العملية غير المتزامنة. |
| virtual [get_CompletedSynchronously](./get_completedsynchronously/)() | يعيد قيمة تشير إلى ما إذا كانت العملية غير المتزامنة قد اكتملت بشكل متزامن. |
| virtual [get_IsCompleted](./get_iscompleted/)() | يعيد قيمة تشير إلى ما إذا كانت العملية غير المتزامنة قد اكتملت. |
| virtual [~IAsyncResult](./~iasyncresult/)() | المدمر. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [smart_ptr](./smart_ptr/) | مؤشر مشترك إلى [IAsyncResult](./). |
## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
