---
title: "System::Text::RegularExpressions::Regex::Split Methode"
linktitle: "Aufteilen"
second_title: "Aspose.Font für C++"
description: "System::Text::RegularExpressions::Regex::Split-Methode. Teilt Zeichenfolge anhand von Regex‑Übereinstimmungen in C++."
type: docs
weight: 900
url: /de/cpp/system.text.regularexpressions/regex/split/
---
## Regex::Split(const String\&) method


Teilt die Zeichenkette anhand von Regex-Treffern.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| input | const String\& | [String](../../../system/string/) zum Aufteilen. |

### ReturnValue

[Array](../../../system/array/) of substrings between matches.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, int) method


Teilt die Zeichenkette anhand von Regex-Treffern.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, int count)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| input | const String\& | [String](../../../system/string/) zum Aufteilen. |
| Anzahl | int | Begrenzung der Teilzeichenfolgenanzahl. |

### ReturnValue

[Array](../../../system/array/) of substrings between matches.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, int, int) method


Teilt eine Eingabezeichenfolge bis zu einer angegebenen maximalen Anzahl von Malen in ein Array von Teilzeichenfolgen, an den Positionen, die durch einen im [Regex](../)-Konstruktor angegebenen regulären Ausdruck definiert sind. Die Suche nach dem regulären Ausdrucksmuster beginnt an einer angegebenen Zeichenposition in der Eingabezeichenfolge.

```cpp
ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, int count, int startat)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Die zu teilende Zeichenfolge. |
| Anzahl | int | Die maximale Anzahl, wie oft die Aufteilung stattfinden kann. |
| startat | int | Die Zeichenposition in der Eingabezeichenfolge, an der die Suche beginnt. |

### ReturnValue

Ein Array von Zeichenfolgen.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, const String\&, int, RegexOptions, TimeSpan) method


Teilt die Zeichenkette anhand von Regexp.

```cpp
static ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, const String &pattern, int count, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Muster | const String\& | Regexp-Muster. |
| count | int | [Match](../../match/) Zahlenlimit. |
| options | RegexOptions | Matching-Optionen. |
| matchTimeout | TimeSpan | Timeout. |

### ReturnValue

[Array](../../../system/array/) of strings between matchse.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Split(const String\&, const String\&, RegexOptions, TimeSpan) method


Teilt die Zeichenkette anhand von Regexp.

```cpp
static ArrayPtr<String> System::Text::RegularExpressions::Regex::Split(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Muster | const String\& | Regexp-Muster. |
| options | RegexOptions | Matching-Optionen. |
| matchTimeout | TimeSpan | Timeout. |

### ReturnValue

[Array](../../../system/array/) of strings between matchse.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
