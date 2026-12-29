---
title: "System::Threading::WaitHandle::WaitAny yöntemi"
linktitle: "WaitAny"
second_title: "Aspose.Font C++ için"
description: "System::Threading::WaitHandle::WaitAny yöntemi. C++'de tutamaçlardan herhangi birinin tetiklenmesini bekler."
type: docs
weight: 200
url: /tr/cpp/system.threading/waithandle/waitany/
---
## WaitHandle::WaitAny(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&) method


İşaretçilerden herhangi birinin tetiklenmesini bekler.

```cpp
static int System::Threading::WaitHandle::WaitAny(const System::ArrayPtr<System::SharedPtr<WaitHandle>> &waitHandles)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| waitHandles | const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\& | Beklenecek tutamaçlar. |

### ReturnValue

Doğru, waitHandles içindeki her öğe bir sinyal aldığında; aksi takdirde yöntem asla dönmez.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## WaitHandle::WaitAny(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, int) method


İşaretçilerden herhangi birinin tetiklenmesini bekler.

```cpp
static int System::Threading::WaitHandle::WaitAny(const System::ArrayPtr<System::SharedPtr<WaitHandle>> &waitHandles, int millisecondsTimeout)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| waitHandles | const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\& | Beklenecek tutamaçlar. |
| millisecondsTimeout | int | [Timeout](../../timeout/) bekleme süresi, milisaniye cinsinden; -1 sonsuz beklemeyi, 0 kontrol et ve dön anlamına gelir, pozitif değerler zaman aşımıdır. |

### ReturnValue

Herhangi bir tutamaç tetiklendiyse doğru, zaman aşımı aşıldıysa yanlış.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## WaitHandle::WaitAny(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, TimeSpan) method


İşaretçilerden herhangi birinin tetiklenmesini bekler.

```cpp
static int System::Threading::WaitHandle::WaitAny(const System::ArrayPtr<System::SharedPtr<WaitHandle>> &waitHandles, TimeSpan timeout)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| waitHandles | const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\& | Beklenecek tutamaçlar. |
| timeout | TimeSpan | Beklenecek milisaniye sayısını temsil eden bir [System::TimeSpan](../../../system/timespan/), ya da süresiz beklemek için -1 milisaniyeyi temsil eden bir [System::TimeSpan](../../../system/timespan/). |

### ReturnValue

Herhangi bir tutamaç tetiklendiyse doğru, zaman aşımı aşıldıysa yanlış.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TimeSpan](../../../system/timespan/)
* Class [WaitHandle](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
