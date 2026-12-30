---
title: "طريقة System::Threading::Interlocked::Exchange"
linktitle: "تبادل"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Threading::Interlocked::Exchange. تقوم بتبادل القيمة على المتغير: تخزن القيمة الجديدة وتعيد القيمة التي كان المتغير يحملها مباشرةً قبل التخزين. غير مُنفّذة في C++."
type: docs
weight: 400
url: /ar/cpp/system.threading/interlocked/exchange/
---
## Interlocked::Exchange(T\&, T) method


يبدل القيمة على المتغير: يخزن القيمة الجديدة ويعيد القيمة التي كان المتغير يحملها مباشرةً قبل التخزين. غير مطبق.

```cpp
template<typename T> static std::enable_if<!IsSupportedInt<T>, T>::type System::Threading::Interlocked::Exchange(T &location1, T value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع المتغير. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| location1 | T\& | مرجع المتغير للتغيير. |
| القيمة | T | القيمة التي سيتم تخزينها. |

### ReturnValue

قيمة المتغير مباشرةً قبل أن يتم تغييرها.

## انظر أيضًا

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::Exchange(T\&, T) method


يبدل القيمة على المتغير: يخزن القيمة الجديدة ويعيد القيمة التي كان المتغير يحملها مباشرةً قبل التخزين.

```cpp
template<typename T> static std::enable_if<IsSupportedInt<T>, T>::type System::Threading::Interlocked::Exchange(T &location1, T value)
```


| معامل | الوصف |
| --- | --- |
| T | نوع المتغير. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| location1 | T\& | مرجع المتغير للتغيير. |
| القيمة | T | القيمة التي سيتم تخزينها. |

### ReturnValue

قيمة المتغير مباشرةً قبل أن يتم تغييرها.

## انظر أيضًا

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
