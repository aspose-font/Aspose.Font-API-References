---
title: "System::String::LastIndexOf Methode"
linktitle: "LastIndexOf"
second_title: "Aspose.Font für C++"
description: "System::String::LastIndexOf Methode. Zeichenrückwärtssuche in C++."
type: docs
weight: 2400
url: /de/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


Rückwärts‑Suche nach Zeichen.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | char_t | Zu suchendes Zeichen. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


Rückwärts‑Suche nach Zeichen.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | char_t | Zu suchendes Zeichen. |
| startIndex | int32_t | [Index](../../index/) zum Starten der Suche bei. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


Rückwärts‑Suche nach Zeichen.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | char_t | Zu suchendes Zeichen. |
| startIndex | int32_t | [Index](../../index/) zum Starten der Suche bei. |
| Anzahl | int32_t | Anzahl der zu durchsuchenden Zeichen |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


Rückwärts‑Suche im Teilstring.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


Rückwärts‑Suche im Teilstring.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


Rückwärts‑Suche im Teilstring.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


Rückwärts‑Suche im Teilstring.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |
| Anzahl | int | Anzahl der zu durchsuchenden Zeichen. |
| comparisonType | StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
