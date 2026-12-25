---
title: "Méthode System::ReadOnlyMemory::ToString"
linktitle: "ToString"
second_title: "Aspose.Font pour C++"
description: "Méthode System::ReadOnlyMemory::ToString. Convertit la mémoire en lecture seule ordinaire en une représentation sous forme de chaîne en C++."
type: docs
weight: 300
url: /fr/cpp/system/readonlymemory/tostring/
---
## ReadOnlyMemory::ToString() const method


Convertit la mémoire en lecture seule ordinaire en une représentation sous forme de chaîne.

```cpp
template<typename T1> std::enable_if<!std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Une chaîne représentant la mémoire.

## Voir aussi

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlyMemory::ToString() const method


Convertit la mémoire en lecture seule de caractères en une représentation sous forme de chaîne.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, char16_t>::value, String>::type System::ReadOnlyMemory<T>::ToString() const
```


### ReturnValue

Une chaîne représentant la mémoire.

## Voir aussi

* Class [String](../../string/)
* Class [ReadOnlyMemory](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
