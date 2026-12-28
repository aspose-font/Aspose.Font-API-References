---
title: "System::Nullable::operator< yöntemi"
linktitle: "operator<"
second_title: "Aspose.Font C++ için"
description: "System::Nullable::operator< yöntemi. Bu değerler üzerine operator<() uygulayarak, geçerli nesne tarafından temsil edilen değerin, belirtilen Nullable nesne tarafından temsil edilen değerden küçük olup olmadığını C++'ta belirler."
type: docs
weight: 1600
url: /tr/cpp/system/nullable/operator_/
---
## Nullable::operator<(const Nullable\<T1\>\&) const method


Bu değerler üzerine [operator<()](./) uygulayarak, geçerli nesne tarafından temsil edilen değerin, belirtilen [Nullable](../) nesne tarafından temsil edilen değerden küçük olup olmadığını belirler.

```cpp
template<typename T1> bool System::Nullable<T>::operator<(const Nullable<T1> &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak [Nullable](../) nesnenin temel tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Karşılaştırılacak [Nullable](../) nesneye sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen [Nullable](../) nesne tarafından temsil edilen değerden küçükse doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<(const T1\&) const method


Bu değerlere [operator<()](./) uygulayarak geçerli nesne tarafından temsil edilen değerin belirtilen değerden küçük olup olmadığını belirler.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator<(const T1 &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak değerin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | const T1\& | Karşılaştırılacak değere sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen değerden küçükse doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<(std::nullptr_t) const method


Her zaman yanlış döndürür.

```cpp
bool System::Nullable<T>::operator<(std::nullptr_t) const
```

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
başlık: System::Nullable::operator> yöntemi
linktitle: operator>
second_title: Aspose.Font for C++
description: 'System::Nullable::operator> yöntemi. Geçerli nesne tarafından temsil edilen değerin, belirtilen Nullable nesne tarafından temsil edilen değerden büyük olup olmadığını C++'da bu değerlere operator>() uygulayarak belirler.'
type: docs
ağırlık: 2000
url: /cpp/system/nullable/operator_/
---
## Nullable::operator>(const Nullable\<T1\>\&) const method


Bu değerlere [operator>()](./) uygulayarak geçerli nesne tarafından temsil edilen değerin, belirtilen [Nullable](../) nesne tarafından temsil edilen değerden büyük olup olmadığını belirler.

```cpp
template<typename T1> bool System::Nullable<T>::operator>(const Nullable<T1> &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak [Nullable](../) nesnenin temel tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Karşılaştırılacak [Nullable](../) nesneye sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen [Nullable](../) nesne tarafından temsil edilen değerden büyükse doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>(const T1\&) const method


Bu değerlere [operator>()](./) uygulayarak geçerli nesne tarafından temsil edilen değerin, belirtilen değerden büyük olup olmadığını belirler.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator>(const T1 &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak değerin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | const T1\& | Karşılaştırılacak değere sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen değerden büyükse doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>(std::nullptr_t) const method


Her zaman yanlış döndürür.

```cpp
bool System::Nullable<T>::operator>(std::nullptr_t) const
```

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
