---
title: "System::ReadOnlyMemory::ToString yöntemi"
linktitle: "ToString"
second_title: "Aspose.Font C++ için"
description: "System::ReadOnlyMemory::ToString yöntemi. Normal yalnızca okunabilir belleği C++'ta bir dize temsiline dönüştürür."
type: docs
weight: 300
url: /tr/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Normal yalnızca okunabilir belleği bir dize temsiline dönüştürür.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Belleği temsil eden bir dize.

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Karakter yalnızca okunabilir belleği bir dize temsiline dönüştürür.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Belleği temsil eden bir dize.

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
