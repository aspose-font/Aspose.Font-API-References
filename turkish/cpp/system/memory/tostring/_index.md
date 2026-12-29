---
title: "System::Memory::ToString yöntemi"
linktitle: "ToString"
second_title: "Aspose.Font C++ için"
description: "System::Memory::ToString yöntemi. Normal belleği C++'ta bir dize temsiline dönüştürür."
type: docs
weight: 500
url: /tr/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Normal belleği bir dize temsiline dönüştürür.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Belleği temsil eden bir dize.

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Karakter belleğini bir dize temsiline dönüştürür.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Belleği temsil eden bir dize.

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
