---
title: "System::String::LastIndexOf metod"
linktitle: "LastIndexOf"
second_title: "Aspose.Font för C++"
description: "System::String::LastIndexOf metod. Teckenbakåtsökning i C++."
type: docs
weight: 2400
url: /sv/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


Bakåtsökning av tecken.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | char_t | Tecken att söka efter. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## Se även

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


Bakåtsökning av tecken.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | char_t | Tecken att söka efter. |
| startIndex | int32_t | [Index](../../index/) att börja sökningen vid. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Se även

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


Bakåtsökning av tecken.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | char_t | Tecken att söka efter. |
| startIndex | int32_t | [Index](../../index/) att börja sökningen vid. |
| count | int32_t | Antal tecken att söka igenom |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Se även

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


Bakåtsökning i delsträng.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| str | const String\& | Delsträng att söka efter. |
| startIndex | int | Position i källsträngen att börja söka igenom. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) läge. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Se även

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


Bakåtsökning i delsträng.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| str | const String\& | Delsträng att söka efter. |
| startIndex | int | Position i källsträngen att börja söka igenom. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Se även

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


Bakåtsökning i delsträng.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| str | const String\& | Delsträng att söka efter. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) läge. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Se även

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


Bakåtsökning i delsträng.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | const String\& | Delsträng att söka efter. |
| startIndex | int | Position i källsträngen att börja söka igenom. |
| count | int | Antal tecken att söka igenom. |
| comparisonType | StringComparison | [Comparison](../../comparison/) läge. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## Se även

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
