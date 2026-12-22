---
title: "طريقة System::Threading::CancellationToken::Register"
linktitle: "Register"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Threading::CancellationToken::Register. تسجل ردًا نداءً سيتم استدعاؤه عند طلب الإلغاء في C++."
type: docs
weight: 400
url: /ar/cpp/system.threading/cancellationtoken/register/
---
## CancellationToken::Register method


يسجل رد نداء سيتم استدعاؤه عندما يُطلب الإلغاء.

```cpp
CancellationTokenRegistration System::Threading::CancellationToken::Register(const Action<> &callback) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| callback | const Action<>\& | الإجراء [Action<>](../../../system/action/) الذي سيتم تنفيذه عند طلب الإلغاء. |

### ReturnValue

كائن [CancellationTokenRegistration](../../cancellationtokenregistration/) يمكن استخدامه لإلغاء تسجيل دالة رد النداء.
## ملاحظات



إذا تم طلب الإلغاء بالفعل، سيتم استدعاء دالة رد النداء فوراً.

## انظر أيضًا

* Class [CancellationTokenRegistration](../../cancellationtokenregistration/)
* Typedef [Action](../../../system/action/)
* Class [CancellationToken](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
