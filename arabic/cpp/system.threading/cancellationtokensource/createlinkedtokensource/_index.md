---
title: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource طريقة"
linktitle: "CreateLinkedTokenSource"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource طريقة. ينشئ مصدر رمز مميز مرتبط يُلغى عندما يُلغى أي من الرموز المقدمة في C++."
type: docs
weight: 600
url: /ar/cpp/system.threading/cancellationtokensource/createlinkedtokensource/
---
## CancellationTokenSource::CreateLinkedTokenSource method


ينشئ مصدر رمز مرتبط يُلغى عندما يُلغى أي من الرموز المقدمة.

```cpp
static SharedPtr<CancellationTokenSource> System::Threading::CancellationTokenSource::CreateLinkedTokenSource(const CancellationToken &token1, const CancellationToken &token2)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| token1 | const CancellationToken\& | الرمز المميز الأول للإلغاء للمراقبة. |
| token2 | const CancellationToken\& | الرمز المميز الثاني للإلغاء للمراقبة. |

### ReturnValue

مصدر رمز مميز جديد سيلغي عندما يُلغي أي من رموز الإدخال.
## ملاحظات



المصدر المعاد سيُلغى فورًا إذا كان أي من رموز الإدخال قد أُلغي بالفعل.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [CancellationTokenSource](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
