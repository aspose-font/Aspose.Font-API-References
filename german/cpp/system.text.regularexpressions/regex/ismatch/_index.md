---
title: "System::Text::RegularExpressions::Regex::IsMatch-Methode"
linktitle: "IsMatch"
second_title: "Aspose.Font für C++"
description: "System::Text::RegularExpressions::Regex::IsMatch-Methode. Prüft das Regex gegen einen String in C++."
type: docs
weight: 500
url: /de/cpp/system.text.regularexpressions/regex/ismatch/
---
## Regex::IsMatch(const String\&, int) method


Führt einen Regex-Abgleich gegen die Zeichenkette durch.

```cpp
bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, int startat=0)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Zielzeichenfolge. |
| startat | int | Startindex. |

### ReturnValue

Wahr, wenn der String dem Regex entspricht, sonst falsch.

## Siehe auch

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::IsMatch(const String\&, const String\&, RegexOptions, TimeSpan, int) method


Prüft, ob die Zeichenkette dem Muster entspricht.

```cpp
static bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Eingabe | const String\& | Eingabezeichenkette. |
| Muster | const String\& | Regexp-Muster. |
| options | RegexOptions | Matching-Optionen. |
| matchTimeout | TimeSpan | Timeout. |
| startat | int | [Match](../../match/) Startposition. |

### ReturnValue

Wahr, wenn eine Übereinstimmung gefunden wird, sonst falsch.

## Siehe auch

* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
