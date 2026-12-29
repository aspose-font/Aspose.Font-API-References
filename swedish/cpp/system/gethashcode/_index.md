---
title: "System::GetHashCode‑metod"
linktitle: "GetHashCode"
second_title: "Aspose.Font för C++"
description: "System::GetHashCode‑metod. Specialisering för std::thread::id; Returnerar hash‑koden för det angivna trådobjektet i C++."
type: docs
weight: 23000
url: /sv/cpp/system/gethashcode/
---
## System::GetHashCode(const std::thread::id\&) method


Specialisering för std::thread::id; Returnerar hash‑koden för det angivna trådobjektet.

```cpp
int System::GetHashCode(const std::thread::id &id)
```

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Returnerar en hash‑kod för det angivna objektet som varken är en smart pekare eller ett undantag.

```cpp
template<typename T> std::enable_if<!std::is_scalar<T>::value &&!System::IsSmartPtr<T>::value &&!System::IsExceptionWrapper<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av objektet för vilket funktionen genererar hash‑kod |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const T\& | En konstant referens till objektet som hash‑koden ska genereras för |

### ReturnValue

Hash‑koden som genererats för det angivna objektet

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Returnerar en hash‑kod för det angivna objektet som är ett undantag.

```cpp
template<typename T> std::enable_if<System::IsExceptionWrapper<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av objektet för vilket funktionen genererar hash‑kod |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const T\& | Den [Exception](../exception/)-omslaget som innehåller objektet som hash‑koden ska genereras för |

### ReturnValue

Hash‑koden som genererats för det angivna objektet

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Returnerar en hash‑kod för det angivna objektet.

```cpp
template<typename T> std::enable_if<!std::is_scalar<T>::value &&System::IsSmartPtr<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av objektet för vilket funktionen genererar hash‑kod |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const T\& | Den [SmartPtr](../smartptr/) som pekar på objektet som hash‑koden ska genereras för |

### ReturnValue

Hash‑koden som genererats för det angivna objektet

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::GetHashCode(const T\&) method


Returnerar en hash‑kod för det angivna skalära värdet.

```cpp
template<typename T> std::enable_if<std::is_scalar<T>::value, int>::type System::GetHashCode(const T &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av värdet för vilket funktionen genererar hash‑kod |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | const T\& | Värdet som hash‑koden ska genereras för |

### ReturnValue

Hash‑koden som genererats för det angivna värdet

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
