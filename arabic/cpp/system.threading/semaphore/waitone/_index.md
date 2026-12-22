---
title: "System::Threading::Semaphore::WaitOne طريقة"
linktitle: "WaitOne"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::Semaphore::WaitOne طريقة. يقفل semaphore. ينفذ انتظارًا غير محدود إذا كان ذلك ضروريًا في C++."
type: docs
weight: 500
url: /ar/cpp/system.threading/semaphore/waitone/
---
## Semaphore::WaitOne() method


يقفل semaphore. يقوم بالانتظار غير المحدود إذا كان ضرورياً.

```cpp
virtual bool System::Threading::Semaphore::WaitOne() override
```


### ReturnValue

دائمًا ما يُعيد true لأنه لا يُعيد إلا عندما يكون semaphore مقفلًا.

## انظر أيضًا

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Semaphore::WaitOne(int) method


يقفل semaphore. يقوم بالانتظار إذا كان ضرورياً.

```cpp
virtual bool System::Threading::Semaphore::WaitOne(int millisecondsTimeout) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| millisecondsTimeout | int | مهلة الانتظار بالميليثانية. |

### ReturnValue

يرجع true إذا كان القفل (semaphore) مقفلًا أو false إذا تجاوزت المهلة.

## انظر أيضًا

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
