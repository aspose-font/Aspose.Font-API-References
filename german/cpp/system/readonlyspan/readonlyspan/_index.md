---
title: "System::ReadOnlySpan::ReadOnlySpan Konstruktor"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font für C++"
description: "System::ReadOnlySpan::ReadOnlySpan Konstruktor. Erstellt einen leeren schreibgeschützten Span in C++."
type: docs
weight: 100
url: /de/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Konstruiert einen leeren schreibgeschützten Span.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Siehe auch

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Konstruiert einen schreibgeschützten Span aus einem regulären Span.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| span | const Span\<T\>\& | Der Span, für den eine schreibgeschützte Ansicht erstellt werden soll. |

## Siehe auch

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Konstruiert einen schreibgeschützten Span aus einem Zeichenkettenliteral.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Parameter | Beschreibung |
| --- | --- |
| N | Literalgröße. |
| T1 | Serice SFINAE-Typ. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Array | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Der Span, für den eine schreibgeschützte Ansicht erstellt werden soll. |

## Siehe auch

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
