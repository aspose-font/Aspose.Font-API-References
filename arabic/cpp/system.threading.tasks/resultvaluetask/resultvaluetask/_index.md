---
title: "System::Threading::Tasks::ResultValueTask::ResultValueTask مُنشئ"
linktitle: "ResultValueTask"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Tasks::ResultValueTask::ResultValueTask مُنشئ. ينشئ ResultValueTask فارغًا غير مهيأ في C++."
type: docs
weight: 100
url: /ar/cpp/system.threading.tasks/resultvaluetask/resultvaluetask/
---
## ResultValueTask::ResultValueTask() constructor


ينشئ ResultValueTask فارغًا غير مهيأ [ResultValueTask](../).

```cpp
System::Threading::Tasks::ResultValueTask<T>::ResultValueTask()
```

## ملاحظات



المهمة غير مكتملة ولا تحتوي على نتيجة. محاولة الحصول على النتيجة ستؤدي إلى رمي استثناء.

## انظر أيضًا

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ResultValueTask::ResultValueTask(const RTaskPtr\<T\>\&) constructor


يبني [ResultValueTask](../) من مؤشر مشترك إلى [ResultTask<T>](../../resulttask/).

```cpp
System::Threading::Tasks::ResultValueTask<T>::ResultValueTask(const RTaskPtr<T> &task)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| مهمة | const RTaskPtr\<T\>\& | المهمة التي سيتم تغليفها. يمكن أن تكون فارغة لمهمة خالية. |
## ملاحظات



ستُمثل [ResultValueTask](../) الحالة والنتيجة للمهمة المقدَّمة.

## انظر أيضًا

* Typedef [RTaskPtr](../../../system/rtaskptr/)
* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ResultValueTask::ResultValueTask(const T\&) constructor


يبني [ResultValueTask](../) مكتملًا بالنتيجة المحددة.

```cpp
System::Threading::Tasks::ResultValueTask<T>::ResultValueTask(const T &result)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| result | const T\& | قيمة النتيجة لتغليفها في مهمة مكتملة. |
## ملاحظات



هذا ينشئ مهمة مكتملة بنجاح تُعيد القيمة فورًا.

## انظر أيضًا

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
