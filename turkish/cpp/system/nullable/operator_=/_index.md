---
title: "System::Nullable::operator<= metodu"
linktitle: "operator<="
second_title: "Aspose.Font C++ için"
description: "System::Nullable::operator<= metodu. C++'da bu değerlere operator<=() uygulayarak, geçerli nesne tarafından temsil edilen değerin belirtilen Nullable nesne tarafından temsil edilen değerden küçük veya eşit olup olmadığını belirler."
type: docs
weight: 1700
url: /tr/cpp/system/nullable/operator_=/
---
## Nullable::operator<=(const Nullable\<T1\>\&) const method


Geçerli nesne tarafından temsil edilen değerin, belirtilen [Nullable](../) nesne tarafından temsil edilen değere [operator<=()](./) uygulanarak küçük veya eşit olup olmadığını belirler.

```cpp
template<typename T1> bool System::Nullable<T>::operator<=(const Nullable<T1> &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak [Nullable](../) nesnenin temel tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Karşılaştırılacak [Nullable](../) nesneye sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen [Nullable](../) nesne tarafından temsil edilen değere küçük veya eşit ise doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(const T1\&) const method


Geçerli nesne tarafından temsil edilen değerin, belirtilen değere [operator<=()](./) uygulanarak küçük veya eşit olup olmadığını belirler.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator<=(const T1 &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak değerin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | const T1\& | Karşılaştırılacak değere sabit bir referans |

### ReturnValue

Geçerli nesne tarafından temsil edilen değer, belirtilen değere küçük veya eşit ise doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator<=(std::nullptr_t) const method


Her zaman yanlış döndürür.

```cpp
bool System::Nullable<T>::operator<=(std::nullptr_t) const
```

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
title: System::Nullable::operator>= metodu
linktitle: operator>=
second_title: Aspose.Font for C++
description: 'System::Nullable::operator>= metodu. Geçerli nesne tarafından temsil edilen değerin, belirtilen Nullable nesne tarafından temsil edilen değere C++'da operator>=() uygulanarak büyük veya eşit olup olmadığını belirler.'
type: docs
weight: 2100
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator>=(const Nullable\<T1\>\&) const method


Geçerli nesne tarafından temsil edilen değerin, belirtilen [Nullable](../) nesne tarafından temsil edilen değere [operator>=()](./) uygulanarak büyük veya eşit olup olmadığını belirler.

```cpp
template<typename T1> bool System::Nullable<T>::operator>=(const Nullable<T1> &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Karşılaştırılacak [Nullable](../) nesnenin temel tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | Karşılaştırılacak [Nullable](../) nesneye sabit bir referans |

### ReturnValue

Doğru, eğer geçerli nesne tarafından temsil edilen değer, belirtilen [Nullable](../) nesne tarafından temsil edilen değerden büyük veya eşitse, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(const T1\&) const method


Bu değerler üzerine [operator>=()](./) uygulayarak, geçerli nesne tarafından temsil edilen değerin, belirtilen nesne tarafından temsil edilen değerden büyük veya eşit olup olmadığını belirler.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, bool>::type System::Nullable<T>::operator>=(const T1 &other) const
```


| Parametre | Açıklama |
| --- | --- |
| T1 | Geçerli nesne tarafından temsil edilen değeri karşılaştırmak için kullanılan değerin temel türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | const T1\& | Geçerli nesneyle karşılaştırmak için kullanılan bir nesneye sabit referans |

### ReturnValue

Doğru, eğer geçerli nesne tarafından temsil edilen değer, belirtilen nesne tarafından temsil edilen değerden büyük veya eşitse, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator>=(std::nullptr_t) const method


Her zaman yanlış döndürür.

```cpp
bool System::Nullable<T>::operator>=(std::nullptr_t) const
```


### ReturnValue

Her zaman - yanlış

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
başlık: System::Nullable::operator|= yöntemi
bağlantı başlığı: operator|=
second_title: Aspose.Font for C++
açıklama: 'System::Nullable::operator|= yöntemi. Belirtilen değeri sağ taraf argümanı olarak kullanarak, geçerli nesne tarafından temsil edilen değere operator|=() uygular C++'ta.'
type: docs
ağırlık: 2200
url: /cpp/system/nullable/operator_=/
---
## Nullable::operator|= method


Belirtilen değeri sağ taraf argümanı olarak kullanarak, geçerli nesne tarafından temsil edilen değere [operator|=()](./) uygular.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator|=(bool other)
```


| Parametre | Açıklama |
| --- | --- |
| T1 | SFINAE'nin çalışması için şablon parametresi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| diğer | bool | Sağ taraf değeri olarak kullanılan bir boolean değer [operator | =()](./) geçerli nesne tarafından temsil edilen değere uygulanır. |

### ReturnValue

Kendisine bir referans.

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
