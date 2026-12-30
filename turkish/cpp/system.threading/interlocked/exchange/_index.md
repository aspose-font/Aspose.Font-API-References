---
title: "System::Threading::Interlocked::Exchange yöntemi"
linktitle: "Exchange"
second_title: "Aspose.Font C++ için"
description: "System::Threading::Interlocked::Exchange yöntemi. Değişken üzerindeki değeri değiştirir: yeni değeri depolar ve depolanmadan hemen önce değişkenin sahip olduğu değeri döndürür. C++'de uygulanmamıştır."
type: docs
weight: 400
url: /tr/cpp/system.threading/interlocked/exchange/
---
## Interlocked::Exchange(T\&, T) method


Değişken üzerindeki değeri değiştirir: yeni değeri depolar ve depolamadan hemen önce değişkenin sahip olduğu değeri döndürür. Uygulanmadı.

```cpp
template<typename T> static std::enable_if<!IsSupportedInt<T>, T>::type System::Threading::Interlocked::Exchange(T &location1, T value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değişken tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location1 | T\& | Değiştirilecek değişken referansı. |
| value | T | Depolanacak değer. |

### ReturnValue

Değişkenin değiştirildiği anda sahip olduğu değer.

## Ayrıca Bakınız

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::Exchange(T\&, T) method


Değişken üzerindeki değeri değiştirir: yeni değeri depolar ve depolamadan hemen önce değişkenin sahip olduğu değeri döndürür.

```cpp
template<typename T> static std::enable_if<IsSupportedInt<T>, T>::type System::Threading::Interlocked::Exchange(T &location1, T value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değişken tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location1 | T\& | Değiştirilecek değişken referansı. |
| value | T | Depolanacak değer. |

### ReturnValue

Değişkenin değiştirildiği anda sahip olduğu değer.

## Ayrıca Bakınız

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
