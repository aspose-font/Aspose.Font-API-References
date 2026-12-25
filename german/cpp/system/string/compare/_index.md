---
title: "Methode System::String::Compare"
linktitle: "Compare"
second_title: "Aspose.Font für C++"
description: "Methode System::String::Compare. Weniger‑gleich‑größer vergleicht zwei Zeichenketten in C++."
type: docs
weight: 6300
url: /de/cpp/system/string/compare/
---
## String::Compare(const String\&, const String\&, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) method


Less-equal-greater vergleicht zwei Strings.

```cpp
static int System::String::Compare(const String &strA, const String &strB, bool ignoreCase, const SharedPtr<System::Globalization::CultureInfo> &ci)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| ignoreCase | bool | Gibt an, ob der Vergleich Groß-/Kleinschreibung ignoriert. |
| ci | const SharedPtr\<System::Globalization::CultureInfo\>\& | Kultur, die für den Vergleich verwendet werden soll. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Typedef [SharedPtr](../../sharedptr/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, const String\&, bool) method


Less-equal-greater vergleicht zwei Strings.

```cpp
static int System::String::Compare(const String &strA, const String &strB, bool ignoreCase=false)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| ignoreCase | bool | Gibt an, ob der Vergleich Groß-/Kleinschreibung ignoriert. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, const String\&, System::StringComparison) method


Less-equal-greater vergleicht zwei Strings.

```cpp
static int System::String::Compare(const String &strA, const String &strB, System::StringComparison comparison_type)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) method


Less-equal-greater vergleicht zwei Teilstrings.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, bool ignoreCase, const SharedPtr<System::Globalization::CultureInfo> &ci)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| indexA | int | Beginn des ersten Teilstrings. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| indexB | int | Beginn des zweiten Teilstrings. |
| Länge | int | Anzahl der zu vergleichenden Zeichen. |
| ignoreCase | bool | Gibt an, ob der Vergleich Groß-/Kleinschreibung ignoriert. |
| ci | const SharedPtr\<System::Globalization::CultureInfo\>\& | Kultur, die für den Vergleich verwendet werden soll. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Typedef [SharedPtr](../../sharedptr/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, bool) method


Less-equal-greater vergleicht zwei Teilstrings.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, bool ignoreCase=false)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| indexA | int | Beginn des ersten Teilstrings. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| indexB | int | Beginn des zweiten Teilstrings. |
| Länge | int | Anzahl der zu vergleichenden Zeichen. |
| ignoreCase | bool | Gibt an, ob der Vergleich Groß-/Kleinschreibung ignoriert. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Compare(const String\&, int, const String\&, int, int, System::StringComparison) method


Less-equal-greater vergleicht zwei Strings.

```cpp
static int System::String::Compare(const String &strA, int indexA, const String &strB, int indexB, int length, System::StringComparison comparison_type)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| strA | const String\& | Erster String zum Vergleichen. |
| indexA | int | Beginn des ersten Teilstrings. |
| strB | const String\& | Zweiter String zum Vergleichen. |
| indexB | int | Beginn des zweiten Teilstrings. |
| Länge | int | Anzahl der zu vergleichenden Zeichen. |
| comparison_type | System::StringComparison | [Comparison](../../comparison/) Modus. |

### ReturnValue

Negativer Wert, wenn das erste Teilzeichenkette kleiner ist als das zweite, Null, wenn sie übereinstimmen, sonst ein positiver Wert.

## Siehe auch

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
