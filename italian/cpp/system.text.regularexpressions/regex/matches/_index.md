---
title: "System::Text::RegularExpressions::Regex::Matches metodo"
linktitle: "Matches"
second_title: "Aspose.Font per C++"
description: "System::Text::RegularExpressions::Regex::Matches metodo. Ottiene tutte le corrispondenze della regex nella stringa fornita mediante corrispondenza ripetuta in C++."
type: docs
weight: 700
url: /it/cpp/system.text.regularexpressions/regex/matches/
---
## Regex::Matches(const String\&, int) method


Restituisce tutte le corrispondenze della regex nella stringa fornita eseguendo il matching ripetutamente.

```cpp
MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, int startat=0)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| input | const String\\& | Stringa di input. |
| startat | int | [Index](../../../system/index/) per iniziare la corrispondenza a. |

### ReturnValue

Raccolta di tutte le corrispondenze trovate.

## Vedi anche

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Matches(const String\&, const String\&, RegexOptions, TimeSpan, int, int) method


Restituisce tutte le corrispondenze tra stringa e modello.

```cpp
static MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0, int length=0)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| input | const String\\& | Stringa di input. |
| modello | const String\\& | Modello Regexp. |
| options | RegexOptions | Opzioni di corrispondenza. |
| matchTimeout | TimeSpan | Timeout. |
| startat | int | [Match](../../match/) posizione iniziale. |
| lunghezza | int | Numero di caratteri da esaminare (0 disabilita il limite). |

### ReturnValue

Tutte le corrispondenze trovate mediante corrispondenza ripetuta.

## Vedi anche

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
