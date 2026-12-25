---
title: "System::String::IndexOf method"
linktitle: "IndexOf"
second_title: "Aspose.Font für C++"
description: "System::String::IndexOf-Methode. Vorwärtsnachschlagen von Zeichen in Teilzeichenkette in C++."
type: docs
weight: 1500
url: /de/cpp/system/string/indexof/
---
## String::IndexOf(char_t, int, int) const method


Vorwärtsnachschlagen eines Zeichens im Teilstring.

```cpp
int System::String::IndexOf(char_t c, int startIndex, int count) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| c | char_t | Zu suchendes Zeichen. |
| startIndex | int | [Index](../../index/) zum Starten der Suche bei. |
| Anzahl | int | Anzahl der zu durchsuchenden Zeichen. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(char_t, int) const method


Vorwärtsnachschlagen eines Zeichens.

```cpp
int System::String::IndexOf(char_t c, int startIndex=0) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| c | char_t | Zu suchendes Zeichen. |
| startIndex | int | [Index](../../index/) zum Starten der Suche bei. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int) const method


Vorwärtsnachschlagen im Teilstring.

```cpp
int System::String::IndexOf(const String &str, int startIndex, int count) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |
| Anzahl | int | Anzahl der zu durchsuchenden Zeichen. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, System::StringComparison) const method


Vorwärtsnachschlagen im Teilstring.

```cpp
int System::String::IndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int) const method


Vorwärtsnachschlagen im Teilstring.

```cpp
int System::String::IndexOf(const String &str, int startIndex=0) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, System::StringComparison) const method


Vorwärtsnachschlagen im Teilstring.

```cpp
int System::String::IndexOf(const String &str, System::StringComparison comparison_type) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | Zu suchender Teilstring. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns 0.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOf(const String\&, int, int, System::StringComparison) const method


Vorwärtsnachschlagen im Teilstring.

```cpp
int System::String::IndexOf(const String &value, int startIndex, int count, System::StringComparison comparisonType) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | const String\& | Zu suchender Teilstring. |
| startIndex | int | Position im Quellstring, ab der die Suche gestartet wird. |
| Anzahl | int | Anzahl der zu durchsuchenden Zeichen. |
| comparisonType | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

[Index](../../index/) of first found substring or -1 if not found. For empty lookup string, always returns startIndex.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
