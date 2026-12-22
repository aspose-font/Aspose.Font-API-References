---
title: "فئة System::Threading::CancellationToken"
linktitle: "CancellationToken"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Threading::CancellationToken. تنشر إشعارًا بأن العمليات يجب إلغاؤها. توفر هذه الفئة آلية للإلغاء التعاوني بين الخيوط، مما يسمح لخيط واحد بإبلاغ الآخرين بأن عملية ما يجب إلغاؤها في C++."
type: docs
weight: 300
url: /ar/cpp/system.threading/cancellationtoken/
---
## CancellationToken class


ينشر إشعارًا بأن العمليات يجب إلغاؤها. توفر هذه الفئة آلية للإلغاء التعاوني بين الخيوط، مما يسمح لخيط واحد بإخطار الخيوط الأخرى بأن العملية يجب إلغاؤها.

```cpp
class CancellationToken : public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CancellationToken](./cancellationtoken/)() | المنشئ الافتراضي. |
| [get_CanBeCanceled](./get_canbecanceled/)() const | يحدد ما إذا كان هذا الـ token قادرًا على أن يكون في الحالة الملغاة. |
| [get_IsCancellationRequested](./get_iscancellationrequested/)() const | يحدد ما إذا تم طلب الإلغاء لهذا الـ token. |
| static [get_None](./get_none/)() | إرجاع قيمة فارغة من نوع [System::Threading::CancellationToken](./). |
| [Register](./register/)(const Action<>\&) const | يسجل رد نداء سيتم استدعاؤه عندما يُطلب الإلغاء. |
| [ThrowIfCancellationRequested](./throwifcancellationrequested/)() const | يرمي استثناء OperationCanceledException إذا تم طلب الإلغاء. |
## ملاحظات



يمكن إلغاء [CancellationToken](./) فقط من خلال مصدره المرتبط [CancellationTokenSource](../cancellationtokensource/).

## انظر أيضًا

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
