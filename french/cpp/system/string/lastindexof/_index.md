---
title: "Méthode System::String::LastIndexOf"
linktitle: "LastIndexOf"
second_title: "Aspose.Font pour C++"
description: "Méthode System::String::LastIndexOf. Recherche de caractère en arrière en C++."
type: docs
weight: 2400
url: /fr/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


Recherche arrière de caractère.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | char_t | Caractère à rechercher. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## Voir aussi

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


Recherche arrière de caractère.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | char_t | Caractère à rechercher. |
| startIndex | int32_t | [Index](../../index/) à partir duquel commencer la recherche. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Voir aussi

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


Recherche arrière de caractère.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | char_t | Caractère à rechercher. |
| startIndex | int32_t | [Index](../../index/) à partir duquel commencer la recherche. |
| count | int32_t | Nombre de caractères à parcourir |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Voir aussi

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


Recherche arrière dans la sous-chaîne.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | Sous-chaîne à rechercher. |
| startIndex | int | Position dans la chaîne source à partir de laquelle commencer la recherche. |
| comparison_type | System::StringComparison | Mode [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Voir aussi

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


Recherche arrière dans la sous-chaîne.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | Sous-chaîne à rechercher. |
| startIndex | int | Position dans la chaîne source à partir de laquelle commencer la recherche. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Voir aussi

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


Recherche arrière dans la sous-chaîne.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | Sous-chaîne à rechercher. |
| comparison_type | System::StringComparison | Mode [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Voir aussi

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


Recherche arrière dans la sous-chaîne.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | const String\& | Sous-chaîne à rechercher. |
| startIndex | int | Position dans la chaîne source à partir de laquelle commencer la recherche. |
| count | int | Nombre de caractères à parcourir. |
| comparisonType | StringComparison | Mode [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## Voir aussi

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
