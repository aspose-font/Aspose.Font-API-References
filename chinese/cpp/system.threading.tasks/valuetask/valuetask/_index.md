---
title: "System::Threading::Tasks::ValueTask::ValueTask 构造函数"
linktitle: "ValueTask"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::Tasks::ValueTask::ValueTask 构造函数。构造一个空的、未初始化的 ValueTask（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system.threading.tasks/valuetask/valuetask/
---
## ValueTask::ValueTask() constructor


构造一个空的、未初始化的 [ValueTask](../)。

```cpp
System::Threading::Tasks::ValueTask::ValueTask()
```

## 备注



任务尚未完成且不包含结果。尝试获取结果将抛出异常。

## 另请参阅

* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ValueTask::ValueTask(const TaskPtr\&) constructor


从指向 [Task](../../task/) 的共享指针构造一个 [ValueTask](../)。

```cpp
System::Threading::Tasks::ValueTask::ValueTask(const TaskPtr &task)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | const TaskPtr\& | 要包装的任务。对于空任务可以为 null。 |
## 备注



提供的任务的状态将由 [ValueTask](../) 表示。

## 另请参阅

* Typedef [TaskPtr](../../../system/taskptr/)
* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
