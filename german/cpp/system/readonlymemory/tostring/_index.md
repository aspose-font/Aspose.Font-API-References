---
title: "System::ReadOnlyMemory::ToString Methode"
linktitle: "ToString"
second_title: "Aspose.Font für C++"
description: "System::ReadOnlyMemory::ToString Methode. Konvertiert den normalen schreibgeschützten Speicher in eine Zeichenkettenrepräsentation in C++."
type: docs
weight: 300
url: /de/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Konvertiert den normalen schreibgeschützten Speicher in eine Zeichenkettenrepräsentation.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Eine Zeichenkette, die den Speicher darstellt.

## Siehe auch

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Konvertiert den zeichenbasierten schreibgeschützten Speicher in eine Zeichenkettenrepräsentation.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Eine Zeichenkette, die den Speicher darstellt.

## Siehe auch

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
