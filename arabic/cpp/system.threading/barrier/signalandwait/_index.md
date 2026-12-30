---
title: "طريقة System::Threading::Barrier::SignalAndWait"
linktitle: "SignalAndWait"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Threading::Barrier::SignalAndWait. تُشير إلى الوصول وتُحجب حتى يصل جميع المشاركين في C++."
type: docs
weight: 500
url: /ar/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


يشير إلى الوصول ويحجب حتى يصل جميع المشاركين.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## انظر أيضًا

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


يشير إلى الوصول ويحجب حتى يصل الجميع أو ينقضي مهلة الانتظار.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) بالمللي ثانية، أو -1 للانتظار إلى الأبد. |

### ReturnValue

صحيح إذا اكتملت المرحلة، خطأ عند انتهاء المهلة. عند انتهاء المهلة يتم إرجاع وصول المستدعي.

## انظر أيضًا

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
