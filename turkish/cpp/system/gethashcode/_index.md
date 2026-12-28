---
title: "System::GetHashCode yöntemi"
linktitle: "HashKodunuAl"
second_title: "Aspose.Font C++ için"
description: "System::GetHashCode yöntemi. std::thread::id için özelleştirme; Belirtilen iş parçacığı nesnesi için C++'da karma kodunu döndürür."
type: docs
weight: 23000
url: /tr/cpp/system/gethashcode/
---
## System::GetHashCode(const std::thread::id\&) method


std::thread::id için özelleştirme; Belirtilen iş parçacığı nesnesi için karma kodunu döndürür.

```cpp
int System::GetHashCode(const std::thread::id &id)
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Akıllı işaretçi ya da istisna olmayan belirtilen nesne için bir karma kodu döndürür.

```cpp
template<typename T> std::enable_if<!std::is_scalar<T>::value &&!System::IsSmartPtr<T>::value &&!System::IsExceptionWrapper<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun karma kodu ürettiği nesnenin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const T\& | Karma kodu üretilecek nesneye const referans |

### ReturnValue

Belirtilen nesne için üretilen karma kodu

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Belirtilen nesne (bir istisna) için bir karma kodu döndürür.

```cpp
template<typename T> std::enable_if<System::IsExceptionWrapper<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun karma kodu ürettiği nesnenin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const T\& | Karma kodu üretilecek nesneyi içeren [Exception](../exception/) sarmalayıcısı |

### ReturnValue

Belirtilen nesne için üretilen karma kodu

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Belirtilen nesne için bir karma kodu döndürür.

```cpp
template<typename T> std::enable_if<!std::is_scalar<T>::value &&System::IsSmartPtr<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun karma kodu ürettiği nesnenin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const T\& | Karma kodu üretilecek nesneyi işaret eden [SmartPtr](../smartptr/) |

### ReturnValue

Belirtilen nesne için üretilen karma kodu

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Belirtilen skaler değer için bir karma kodu döndürür.

```cpp
template<typename T> std::enable_if<std::is_scalar<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Fonksiyonun karma kodu ürettiği değerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const T\& | Karma kodu üretilecek değer |

### ReturnValue

Belirtilen değer için üretilen karma kodu

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
