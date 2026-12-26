---
title: "Конструктор System::ReadOnlySpan::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font для C++"
description: "Конструктор System::ReadOnlySpan::ReadOnlySpan. Создаёт пустой только‑для‑чтения span в C++."
type: docs
weight: 100
url: /ru/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Создаёт пустой спан только для чтения.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## См. также

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Создает только для чтения span из обычного span.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| span | const Span\<T\>\& | Span, для которого создаётся только‑для‑чтения представление. |

## См. также

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Создает только для чтения span из строкового литерала.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Параметр | Описание |
| --- | --- |
| N | Размер литерала. |
| T1 | Тип SFINAE Serice. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| массив | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Span, для которого создаётся только‑для‑чтения представление. |

## См. также

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
