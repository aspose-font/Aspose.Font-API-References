---
title: "System::Threading::Tasks::WhenAny-metod"
linktitle: "WhenAny"
second_title: "Aspose.Font för C++"
description: "System::Threading::Tasks::WhenAny-metod. Skapar en uppgift som slutförs när någon av de angivna uppgifterna har slutförts i C++."
type: docs
weight: 2800
url: /sv/cpp/system.threading.tasks/whenany/
---
## System::Threading::Tasks::WhenAny(const ArrayPtr\<RTaskPtr\<TResult\>\>\&) method


Skapar en uppgift som slutförs när någon av de angivna uppgifterna har slutförts.

```cpp
template<typename TResult> RTaskPtr<RTaskPtr<TResult>> System::Threading::Tasks::WhenAny(const ArrayPtr<RTaskPtr<TResult>> &tasks)
```


| Parameter | Beskrivning |
| --- | --- |
| TResult | Typen av den slutförda uppgiftens resultat. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uppgifter | const ArrayPtr\<RTaskPtr\<TResult\>\>\& | Uppgifterna att vänta på för att slutföras. |

### ReturnValue

En uppgift som returnerar den första slutförda uppgiften när någon uppgift slutförs.

## Se även

* Typedef [RTaskPtr](../../system/rtaskptr/)
* Typedef [ArrayPtr](../../system/arrayptr/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
## System::Threading::Tasks::WhenAny(const ArrayPtr\<TaskPtr\>\&) method


Skapar en uppgift som slutförs när någon av de angivna uppgifterna har slutförts.

```cpp
RTaskPtr<TaskPtr> System::Threading::Tasks::WhenAny(const ArrayPtr<TaskPtr> &tasks)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uppgifter | const ArrayPtr\<TaskPtr\>\& | Uppgifterna att vänta på för att slutföras. |

### ReturnValue

En uppgift som representerar slutförandet av en av de angivna uppgifterna.

## Se även

* Typedef [RTaskPtr](../../system/rtaskptr/)
* Typedef [TaskPtr](../../system/taskptr/)
* Typedef [ArrayPtr](../../system/arrayptr/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
## System::Threading::Tasks::WhenAny(const SharedPtr\<Collections::Generic::IEnumerable\<RTaskPtr\<TResult\>\>\>\&) method


Skapar en uppgift som slutförs när någon av de angivna uppgifterna har slutförts.

```cpp
template<typename TResult> RTaskPtr<RTaskPtr<TResult>> System::Threading::Tasks::WhenAny(const SharedPtr<Collections::Generic::IEnumerable<RTaskPtr<TResult>>> &tasks)
```


| Parameter | Beskrivning |
| --- | --- |
| TResult | Typen av den slutförda uppgiftens resultat. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uppgifter | const SharedPtr\<Collections::Generic::IEnumerable\<RTaskPtr\<TResult\>\>\>\& | Uppgifterna att vänta på för att slutföras. |

### ReturnValue

En uppgift som returnerar den första slutförda uppgiften när någon uppgift slutförs.

## Se även

* Typedef [RTaskPtr](../../system/rtaskptr/)
* Typedef [SharedPtr](../../system/sharedptr/)
* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
## System::Threading::Tasks::WhenAny(const SharedPtr\<Collections::Generic::IEnumerable\<TaskPtr\>\>\&) method


Skapar en uppgift som slutförs när någon av de angivna uppgifterna har slutförts.

```cpp
RTaskPtr<TaskPtr> System::Threading::Tasks::WhenAny(const SharedPtr<Collections::Generic::IEnumerable<TaskPtr>> &tasks)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uppgifter | const SharedPtr\<Collections::Generic::IEnumerable\<TaskPtr\>\>\& | Uppgifterna att vänta på för att slutföras. |

### ReturnValue

En uppgift som representerar slutförandet av en av de angivna uppgifterna.

## Se även

* Typedef [RTaskPtr](../../system/rtaskptr/)
* Typedef [TaskPtr](../../system/taskptr/)
* Typedef [SharedPtr](../../system/sharedptr/)
* Class [IEnumerable](../../system.collections.generic/ienumerable/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
