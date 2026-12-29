---
title: "System::Threading::Tasks::ResultValueTask::ConfigureAwait طريقة"
linktitle: "ConfigureAwait"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Tasks::ResultValueTask::ConfigureAwait طريقة. يضبط مُنتظرًا لهذه المهمة في C++."
type: docs
weight: 300
url: /ar/cpp/system.threading.tasks/resultvaluetask/configureawait/
---
## ResultValueTask::ConfigureAwait method


يضبط مُنتظر (awaiter) لهذه المهمة.

```cpp
Runtime::CompilerServices::ConfiguredResultValueTaskAwaitable<T> System::Threading::Tasks::ResultValueTask<T>::ConfigureAwait(bool continueOnCapturedContext) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| continueOnCapturedContext | bool | صحيح لمحاولة نقل الاستمرار إلى السياق الأصلي المُلتقط؛ وإلا، خاطئ. |

### ReturnValue

ConfiguredResultValueTaskAwaitable<T> كائن يضبط كيفية تصرف المُنتظرين لهذه المهمة.

## انظر أيضًا

* Class [ConfiguredResultValueTaskAwaitable](../../../system.runtime.compilerservices/configuredresultvaluetaskawaitable/)
* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
