---
title: "Constructor System::ReadOnlySpan::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font para C++"
description: "Constructor System::ReadOnlySpan::ReadOnlySpan. Construye un span de solo lectura vacío en C++."
type: docs
weight: 100
url: /es/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Construye un span de solo lectura vacío.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Ver también

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Construye un span de solo lectura a partir de un span regular.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const Span\<T\>\& | El span del cual crear una vista de solo lectura. |

## Ver también

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Construye un span de solo lectura a partir de un literal de cadena.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Parámetro | Descripción |
| --- | --- |
| N | Tamaño literal. |
| T1 | Tipo SFINAE Serice. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | El span del cual crear una vista de solo lectura. |

## Ver también

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
