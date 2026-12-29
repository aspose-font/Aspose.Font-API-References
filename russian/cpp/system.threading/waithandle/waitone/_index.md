---
title: "System::Threading::WaitHandle::WaitOne метод"
linktitle: "WaitOne"
second_title: "Aspose.Font для C++"
description: "System::Threading::WaitHandle::WaitOne метод. Ожидает срабатывания дескриптора неограниченный период в C++."
type: docs
weight: 600
url: /ru/cpp/system.threading/waithandle/waitone/
---
## WaitHandle::WaitOne() method


Ожидает срабатывания дескриптора бесконечно долго.

```cpp
virtual bool System::Threading::WaitHandle::WaitOne()
```


### ReturnValue

Всегда возвращает true, так как тайм-аут не происходит.

## См. также

* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## WaitHandle::WaitOne(int) method


Ожидает срабатывания дескриптора.

```cpp
virtual bool System::Threading::WaitHandle::WaitOne(int millisecondsTimeout)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) для ожидания, в миллисекундах; -1 означает бесконечное ожидание, 0 — проверка и возврат, положительные значения — тайм-ауты. |

### ReturnValue

True, если дескриптор сработал, false, если время ожидания превышено.

## См. также

* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## WaitHandle::WaitOne(int, bool) method


Ожидает срабатывания дескриптора.

```cpp
virtual bool System::Threading::WaitHandle::WaitOne(int millisecondsTimeout, bool exitContext)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) для ожидания, в миллисекундах; -1 означает бесконечное ожидание, 0 — проверка и возврат, положительные значения — тайм-ауты. |
| exitContext | bool | Если true, ожидание должно снять блокировку с дескриптора перед ожиданием его. |

### ReturnValue

True, если дескриптор сработал, false, если время ожидания превышено.

## См. также

* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## WaitHandle::WaitOne(TimeSpan) method


Ожидает срабатывания дескриптора.

```cpp
virtual bool System::Threading::WaitHandle::WaitOne(TimeSpan timeout)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| timeout | TimeSpan | Объект [System::TimeSpan](../../../system/timespan/) представляющий количество миллисекунд для ожидания, либо [System::TimeSpan](../../../system/timespan/) представляющий -1 миллисекунд для бесконечного ожидания. |

### ReturnValue

True, если дескриптор сработал, false, если время ожидания превышено.

## См. также

* Class [TimeSpan](../../../system/timespan/)
* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
