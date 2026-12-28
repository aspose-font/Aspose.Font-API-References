---
title: "System::Threading::Interlocked::CompareExchange yöntemi"
linktitle: "CompareExchange"
second_title: "Aspose.Font C++ için"
description: "System::Threading::Interlocked::CompareExchange yöntemi. Değişken üzerindeki değeri karşılaştırmalı değiştirir: değişkenin belirli bir değere eşit olup olmadığını kontrol eder ve yalnızca saklanan değer beklenenle eşleşiyorsa yeni değeri depolar C++'ta."
type: docs
weight: 200
url: /tr/cpp/system.threading/interlocked/compareexchange/
---
## Interlocked::CompareExchange(int32_t\&, int32_t, int32_t, bool\&) method


Değişken üzerindeki değeri karşılaştırma-değiştirme: değişkenin belirli bir değere eşit olup olmadığını kontrol eder ve saklanan değer beklenenle eşleşiyorsa yeni değeri depolar.

```cpp
static int32_t System::Threading::Interlocked::CompareExchange(int32_t &location1, int32_t value, int32_t comparand, bool &succeeded)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location1 | int32_t\& | Değiştirilecek değişken referansı. |
| value | int32_t | Depolanacak değer. |
| karşılaştırılan | int32_t | Değiş tokuş öncesinde değişkenin değerini karşılaştırmak için değer. |
| başarılı | bool\& | Değiş tokuş gerçekleştiğinde true, aksi takdirde false olarak ayarlanan değişkene referans. |

### ReturnValue

İşlem başlangıcındaki değişkenin değeri, değiştirildiği ya da değişmediği fark etmeksizin.

## Ayrıca Bakınız

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::CompareExchange(T\&, T, T) method


Değişken üzerindeki değeri karşılaştırma-değiştirme: değişkenin belirli bir değere eşit olup olmadığını kontrol eder ve saklanan değer beklenenle eşleşiyorsa yeni değeri depolar. Uygulanmadı.

```cpp
template<typename T> static std::enable_if<!IsSupportedInt<T>, T>::type System::Threading::Interlocked::CompareExchange(T &location1, T value, T comparand)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değişken tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location1 | T\& | Değiştirilecek değişken referansı. |
| value | T | Depolanacak değer. |
| karşılaştırılan | T | Değiş tokuş öncesinde değişkenin değerini karşılaştırmak için değer. |

### ReturnValue

İşlem başlangıcındaki değişkenin değeri, değiştirildiği ya da değişmediği fark etmeksizin.

## Ayrıca Bakınız

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Interlocked::CompareExchange(T\&, T, T) method


Değişken üzerindeki değeri karşılaştırma-değiştirme: değişkenin belirli bir değere eşit olup olmadığını kontrol eder ve saklanan değer beklenenle eşleşiyorsa yeni değeri depolar.

```cpp
template<typename T> static std::enable_if<IsSupportedInt<T>, T>::type System::Threading::Interlocked::CompareExchange(T &location1, T value, T comparand)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değişken tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location1 | T\& | Değiştirilecek değişken referansı. |
| value | T | Depolanacak değer. |
| karşılaştırılan | T | Değiş tokuş öncesinde değişkenin değerini karşılaştırmak için değer. |

### ReturnValue

İşlem başlangıcındaki değişkenin değeri, değiştirildiği ya da değişmediği fark etmeksizin.

## Ayrıca Bakınız

* Class [Interlocked](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
