---
title: "فئة System::Threading::CancellationTokenRegistration"
linktitle: "CancellationTokenRegistration"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Threading::CancellationTokenRegistration. تمثل تسجيلًا لرد نداء رمز إلغاء في C++."
type: docs
weight: 400
url: /ar/cpp/system.threading/cancellationtokenregistration/
---
## CancellationTokenRegistration class


يمثل تسجيلًا لاستدعاء رد نداء رمز الإلغاء.

```cpp
class CancellationTokenRegistration
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Dispose](./dispose/)() | يقوم بإلغاء التسجيل وإزالة رد النداء من المصدر المرتبط [CancellationTokenSource](../cancellationtokensource/). بعد استدعاء هذه الطريقة، لن يتم استدعاء رد النداء المسجل عندما يتم إلغاء مصدر إلغاء الإشارة المرتبط [CancellationTokenSource](../cancellationtokensource/). |
## ملاحظات


تسمح هذه الفئة بإلغاء تسجيل رد النداء من رمز إلغاء الإشارة. عند إلغاءها، تقوم بإزالة رد النداء من المصدر المرتبط [CancellationTokenSource](../cancellationtokensource/).
يجب عدم إنشاء هذه الفئة مباشرةً - يتم إرجاعها بواسطة طرق تسجيل [CancellationToken](../cancellationtoken/).

## انظر أيضًا

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
