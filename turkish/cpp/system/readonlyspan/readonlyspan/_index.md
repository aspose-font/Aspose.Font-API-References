---
title: "System::ReadOnlySpan::ReadOnlySpan yapıcı"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font C++ için"
description: "System::ReadOnlySpan::ReadOnlySpan yapıcı. C++'de boş bir salt okunur aralık oluşturur."
type: docs
weight: 100
url: /tr/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Boş bir yalnızca okuma span'ı oluşturur.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Ayrıca Bakınız

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Normal bir span'dan yalnızca okuma span'ı oluşturur.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const Span\<T\>\& | Salt okunur bir görünüm oluşturulacak aralık. |

## Ayrıca Bakınız

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Bir dize sabitinden yalnızca okuma span'ı oluşturur.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Parametre | Açıklama |
| --- | --- |
| N | Literal boyutu. |
| T1 | Serice SFINAE türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dizi | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Salt okunur bir görünüm oluşturulacak aralık. |

## Ayrıca Bakınız

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
