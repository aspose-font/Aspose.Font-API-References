---
title: "Metodo System::Text::RegularExpressions::Regex::IsMatch"
linktitle: "IsMatch"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::RegularExpressions::Regex::IsMatch. Verifica se la regex corrisponde alla stringa in C++."
type: docs
weight: 500
url: /it/cpp/system.text.regularexpressions/regex/ismatch/
---
## Regex::IsMatch(const String\&, int) method


Confronta la regex con la stringa.

```cpp
bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, int startat=0)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| input | const String\\& | Stringa di destinazione. |
| startat | int | Indice di inizio. |

### ReturnValue

Vero se la stringa corrisponde alla regex, falso altrimenti.

## Vedi anche

* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::IsMatch(const String\&, const String\&, RegexOptions, TimeSpan, int) method


Verifica se la stringa corrisponde al modello.

```cpp
static bool System::Text::RegularExpressions::Regex::IsMatch(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| input | const String\\& | Stringa di input. |
| modello | const String\\& | Modello Regexp. |
| options | RegexOptions | Opzioni di corrispondenza. |
| matchTimeout | TimeSpan | Timeout. |
| startat | int | [Match](../../match/) posizione iniziale. |

### ReturnValue

Vero se viene trovata una corrispondenza, falso altrimenti.

## Vedi anche

* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
