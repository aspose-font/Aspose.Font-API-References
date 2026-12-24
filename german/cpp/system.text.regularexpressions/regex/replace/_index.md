---
title: "System::Text::RegularExpressions::Regex::Replace-Methode"
linktitle: "Replace"
second_title: "Aspose.Font für C++"
description: "System::Text::RegularExpressions::Regex::Replace-Methode. Ersetzt alle Übereinstimmungen des regulären Ausdrucks in einer Zeichenfolge durch die Ersatzzeichenfolge in C++."
type: docs
weight: 800
url: /de/cpp/system.text.regularexpressions/regex/replace/
---
## Regex::Replace(const String\&, const char_t *) method


Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const char_t *replacement)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Ersatz | const char_t * | Ersatzzeichenfolge. |

### ReturnValue

Eingabezeichenfolge, bei der alle Regex‑Übereinstimmungen durch die Ersatzzeichenfolge ersetzt wurden.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&) method


Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Auswerter | const MatchEvaluator\& | Delegat zum Erzeugen von Ersetzungszeichenketten basierend auf Übereinstimmungen. |

### ReturnValue

Eingabezeichenketten mit allen ersetzten Übereinstimmungen.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&, int) method


Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator, int count)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Auswerter | const MatchEvaluator\& | Delegat zum Erzeugen von Ersetzungszeichenketten basierend auf Übereinstimmungen. |
| Anzahl | int | Begrenzung der Anzahl von Ersetzungen. |

### ReturnValue

Eingabezeichenketten mit allen ersetzten Übereinstimmungen.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const MatchEvaluator\&, int, int) method


Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const MatchEvaluator &evaluator, int count, int startat)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Auswerter | const MatchEvaluator\& | Delegat zum Erzeugen von Ersetzungszeichenketten basierend auf Übereinstimmungen. |
| Anzahl | int | Begrenzung der Anzahl von Ersetzungen. |
| startat | int | [Index](../../../system/index/) im Eingabestring, ab dem die Ersetzung beginnen soll. |

### ReturnValue

Eingabezeichenketten mit allen ersetzten Übereinstimmungen.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&) method


Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Ersatz | const String\& | Ersatzzeichenfolge. |

### ReturnValue

Eingabezeichenfolge, bei der alle Regex‑Übereinstimmungen durch die Ersatzzeichenfolge ersetzt wurden.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, int) method


Ersetzt Teilzeichenketten in der Zeichenkette. Nicht implementiert.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement, int count)
```

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, int, int) method


Ersetzt Teilzeichenketten in der Zeichenkette. Nicht implementiert.

```cpp
String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &replacement, int count, int startat)
```

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const char_t *, const char_t *) method


Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const char_t *pattern, const char_t *replacement)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| pattern | const char_t * | [Regex](../)-Muster. |
| Ersatz | const char_t * | Ersatzzeichenfolge. |

### ReturnValue

Eingabezeichenfolge, bei der alle Regex‑Übereinstimmungen durch die Ersatzzeichenfolge ersetzt wurden.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const char_t *) method


Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const char_t *replacement)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| pattern | const String\& | [Regex](../)-Muster. |
| Ersatz | const char_t * | Ersatzzeichenfolge. |

### ReturnValue

Eingabezeichenfolge, bei der alle Regex‑Übereinstimmungen durch die Ersatzzeichenfolge ersetzt wurden.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const MatchEvaluator\&) method


Ersetzt Regex-Treffer.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const MatchEvaluator &evaluator)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Muster | const String\& | Regexp-Muster. |
| Auswerter | const MatchEvaluator\& | Delegat zum Erzeugen einer Ersetzungszeichenkette für jede Übereinstimmung. |

### ReturnValue

[String](../../../system/string/) with all matches replaced.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const MatchEvaluator\&, RegexOptions) method


Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten (statische Funktion).

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const MatchEvaluator &evaluator, RegexOptions options)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| pattern | const String\& | [Regex](../)-Muster. |
| Auswerter | const MatchEvaluator\& | Delegat zum Erzeugen von Ersetzungszeichenketten basierend auf Übereinstimmungen. |
| options | RegexOptions | [Regex](../)-Optionen. |

### ReturnValue

Eingabezeichenketten mit allen ersetzten Übereinstimmungen.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [MatchEvaluator](../../matchevaluator/)
* Enum [RegexOptions](../../regexoptions/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const String\&) method


Ersetzt Regex-Treffer.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const String &replacement)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Muster | const String\& | Regexp-Muster. |
| Ersatz | const String\& | Ersatzzeichenfolge. |

### ReturnValue

[String](../../../system/string/) with all matches replaced.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Replace(const String\&, const String\&, const String\&, RegexOptions) method


Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette.

```cpp
static String System::Text::RegularExpressions::Regex::Replace(const String &input, const String &pattern, const String &replacement, RegexOptions options)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| pattern | const String\& | [Regex](../)-Muster. |
| Ersatz | const String\& | Ersatzzeichenfolge. |
| options | RegexOptions | [Regex](../)-Optionen. |

### ReturnValue

Eingabezeichenfolge, bei der alle Regex‑Übereinstimmungen durch die Ersatzzeichenfolge ersetzt wurden.

## Siehe auch

* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
