---
title: "System::Char::IsSurrogatePair metodo"
linktitle: "IsSurrogatePair"
second_title: "Aspose.Font per C++"
description: "System::Char::IsSurrogatePair metodo. Determina se i due caratteri specificati formano una coppia di surrogate UTF-16 in C++."
type: docs
weight: 1700
url: /it/cpp/system/char/issurrogatepair/
---
## Char::IsSurrogatePair(char_t, char_t) method


Determina se i due caratteri specificati per una coppia di surrogati UTF-16.

```cpp
static bool System::Char::IsSurrogatePair(char_t highSurrogate, char_t lowSurrogate)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| highSurrogate | char_t | Un carattere che viene testato per essere un surrogate alto |
| lowSurrogate | char_t | Un carattere che viene testato per essere un surrogate basso |

### ReturnValue

Vero se i caratteri specificati formano una coppia di surrogate, altrimenti - falso

## Vedi anche

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::IsSurrogatePair(const String\&, int) method


Determina se due caratteri consecutivi nel buffer di caratteri specificato formano una coppia di surrogati.

```cpp
static bool System::Char::IsSurrogatePair(const String &str, int index)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| str | const String\\& | Una stringa |
| indice | int | Un indice a base zero nel buffer specificato in cui inizia la sequenza di caratteri da testare |

### ReturnValue

Vero se i caratteri specificati sono una coppia di surrogate, altrimenti - falso

## Vedi anche

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
