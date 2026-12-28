---
title: "System::ReadOnlySpan::ReadOnlySpan konstruktor"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font för C++"
description: "System::ReadOnlySpan::ReadOnlySpan konstruktor. Skapar ett tomt read‑only‑spann i C++."
type: docs
weight: 100
url: /sv/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Skapar en tom skrivskyddad span.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Se även

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Skapar en skrivskyddad span från en vanlig span.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| span | const Span\<T\>\& | Spannet att skapa en read‑only‑vy av. |

## Se även

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Skapar en skrivskyddad span från en strängliteral.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Parameter | Beskrivning |
| --- | --- |
| N | Literal storlek. |
| T1 | Serice SFINAE typ. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| array | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Spannet att skapa en read‑only‑vy av. |

## Se även

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
