---
title: "System::Text::RegularExpressions::RegexOptions‑enum"
linktitle: "RegexOptions"
second_title: "Aspose.Font för C++"
description: "System::Text::RegularExpressions::RegexOptions‑enum. Regex‑alternativ i C++."
type: docs
weight: 900
url: /sv/cpp/system.text.regularexpressions/regexoptions/
---
## RegexOptions enum


[Regex](../regex/) options.

```cpp
enum class RegexOptions
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Ingen | 0 | Standardbeteende. |
| Kompilerad | 1 | Kompilera regex för prestanda. Utförs alltid som standard. |
| CultureInvariant | 2 | Använd kultur‑invariant matchning. Ignoreras. |
| ECMAScript | 4 | Använd ECMAScript‑syntax. Ignoreras. |
| ExplicitCapture | 8 | Endast explicit fångst. Ignoreras. |
| IgnoreCase | 16 | Ignorera skiftläge vid matchning. |
| IgnorePatternWhitespace | 32 | Ignorera blanksteg i mönster. Stöds ej. |
| Multiline | 64 | Behandla '^' och '$' som början och slut på en rad, inte på hela strängen. |
| RightToLeft | 128 | Höger-till-vänster matchning. Stöds ej. |
| Enrad | 256 | Gör så att '.' matchar vilket tecken som helst utan undantag (normalt matchas inte radbrytningstecken). |

## Se även

* Namespace [System::Text::RegularExpressions](../)
* Library [Aspose.Font for C++](../../)
