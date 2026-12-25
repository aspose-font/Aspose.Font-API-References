---
title: "System::Memory::ToString méthode"
linktitle: "ToString"
second_title: "Aspose.Font pour C++"
description: "System::Memory::ToString méthode. Convertit la mémoire ordinaire en une représentation sous forme de chaîne en C++."
type: docs
weight: 500
url: /fr/cpp/system/memory/tostring/
---
## Memory::ToString() const method


Convertit la mémoire ordinaire en une représentation sous forme de chaîne.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Une chaîne représentant la mémoire.

## Voir aussi

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Memory::ToString() const method


Convertit la mémoire de caractères en une représentation sous forme de chaîne.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::Memory<T>::ToString() const
```


### ReturnValue

Une chaîne représentant la mémoire.

## Voir aussi

* Class [String](../../string/)
* Class [Memory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
