---
title: "System::Threading::Tasks::ValueTask::ConfigureAwait طريقة"
linktitle: "ConfigureAwait"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Tasks::ValueTask::ConfigureAwait طريقة. يقوم بتكوين مُنتظر لهذه المهمة في C++."
type: docs
weight: 300
url: /ar/cpp/system.threading.tasks/valuetask/configureawait/
---
## ValueTask::ConfigureAwait method


يضبط مُنتظر (awaiter) لهذه المهمة.

```cpp
Runtime::CompilerServices::ConfiguredValueTaskAwaitable System::Threading::Tasks::ValueTask::ConfigureAwait(bool continueOnCapturedContext) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| continueOnCapturedContext | bool | صحيح لمحاولة نقل الاستمرار إلى السياق الأصلي المُلتقط؛ وإلا، خاطئ. |

### ReturnValue

ConfiguredValueTaskAwaitable كائن يضبط كيفية تصرف المُنتظرين لهذه المهمة.

## انظر أيضًا

* Class [ConfiguredValueTaskAwaitable](../../../system.runtime.compilerservices/configuredvaluetaskawaitable/)
* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
