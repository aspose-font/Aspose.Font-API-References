---
title: "System::Threading::Tasks::ResultValueTask::operator== طريقة"
linktitle: "operator=="
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Tasks::ResultValueTask::operator== طريقة. عامل المساواة لـ ResultValueTask في C++."
type: docs
weight: 1200
url: /ar/cpp/system.threading.tasks/resultvaluetask/operator==/
---
## ResultValueTask::operator== method


عامل المساواة لـ [ResultValueTask](../).

```cpp
bool System::Threading::Tasks::ResultValueTask<T>::operator==(const ResultValueTask &other) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| other | const ResultValueTask\& | الـ [ResultValueTask](../) الآخر للمقارنة مع هذه المثيلة. |

### ReturnValue

bool صحيح إذا كان كلا المهمتين لهما نفس قيمة النتيجة أو يشيران إلى نفس المهمة الأساسية؛ وإلا، خطأ.
## ملاحظات



إذا كان أي من الكائنين يحتوي على قيمة نتيجة مباشرة، يتم مقارنة القيم مباشرة. وإلا، يتم مقارنة مؤشرات المهمة الأساسية.
## انظر أيضًا

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
