---
title: "Costruttore System::ReadOnlySpan::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font per C++"
description: "Costruttore System::ReadOnlySpan::ReadOnlySpan. Costruisce uno span di sola lettura vuoto in C++."
type: docs
weight: 100
url: /it/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Costruisce uno span di sola lettura vuoto.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Vedi anche

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Costruisce uno span di sola lettura da uno span regolare.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const Span\<T\>\& | Lo span di cui creare una vista di sola lettura. |

## Vedi anche

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Costruisce uno span di sola lettura da un letterale di stringa.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Parametro | Descrizione |
| --- | --- |
| N | Dimensione letterale. |
| T1 | Tipo SFINAE Serice. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| array | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Lo span di cui creare una vista di sola lettura. |

## Vedi anche

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
