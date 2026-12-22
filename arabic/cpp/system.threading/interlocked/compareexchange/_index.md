---
title: "طريقة System::Threading::Interlocked::CompareExchange"
linktitle: "CompareExchange"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Threading::Interlocked::CompareExchange. تقوم بمقارنة وتبادل القيمة على المتغير: تتحقق إذا كان المتغير يساوي قيمة معينة وتخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة في C++."
type: docs
weight: 200
url: /ar/cpp/system.threading/interlocked/compareexchange/
---
## Interlocked::CompareExchange(int32_t\&, int32_t, int32_t, bool\&) method


يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة.

```cpp
static int32_t System::Threading::Interlocked::CompareExchange(int32_t &location1, int32_t value, int32_t comparand, bool &succeeded)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| location1 | int32_t\& | مرجع المتغير للتغيير. |
| القيمة | int32_t | القيمة التي سيتم تخزينها. |
| comparand | int32_t | القيمة التي تُقارن بها قيمة المتغير قبل التبادل. |
| نجح | bool\& | إشارة إلى المتغيّر الذي يُضبط إلى true إذا حدث التبادل وإلى false خلاف ذلك. |

### ReturnValue

قيمة المتغيّر عند بدء العملية بغض النظر عما إذا تم تغييره أم لا.

## انظر أيضًا

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::CompareExchange(T\&, T, T) method


يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة. غير مطبق.

```cpp
template<typename T> static std::enable_if<!IsSupportedInt<T>, T>::type System::Threading::Interlocked::CompareExchange(T &location1, T value, T comparand)
```


| معامل | الوصف |
| --- | --- |
| T | نوع المتغير. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| location1 | T\& | مرجع المتغير للتغيير. |
| القيمة | T | القيمة التي سيتم تخزينها. |
| comparand | T | القيمة التي تُقارن بها قيمة المتغير قبل التبادل. |

### ReturnValue

قيمة المتغيّر عند بدء العملية بغض النظر عما إذا تم تغييره أم لا.

## انظر أيضًا

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::CompareExchange(T\&, T, T) method


يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة.

```cpp
template<typename T> static std::enable_if<IsSupportedInt<T>, T>::type System::Threading::Interlocked::CompareExchange(T &location1, T value, T comparand)
```


| معامل | الوصف |
| --- | --- |
| T | نوع المتغير. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| location1 | T\& | مرجع المتغير للتغيير. |
| القيمة | T | القيمة التي سيتم تخزينها. |
| comparand | T | القيمة التي تُقارن بها قيمة المتغير قبل التبادل. |

### ReturnValue

قيمة المتغيّر عند بدء العملية بغض النظر عما إذا تم تغييره أم لا.

## انظر أيضًا

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
