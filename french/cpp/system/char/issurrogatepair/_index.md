---
title: "System::Char::IsSurrogatePair méthode"
linktitle: "IsSurrogatePair"
second_title: "Aspose.Font pour C++"
description: "System::Char::IsSurrogatePair méthode. Détermine si les deux caractères spécifiés forment une paire de substituants UTF-16 en C++."
type: docs
weight: 1700
url: /fr/cpp/system/char/issurrogatepair/
---
## Char::IsSurrogatePair(char_t, char_t) method


Détermine si les deux caractères spécifiés forment une paire de substituants UTF-16.

```cpp
static bool System::Char::IsSurrogatePair(char_t highSurrogate, char_t lowSurrogate)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| highSurrogate | char_t | Un caractère qui est testé pour être un substituant haut |
| lowSurrogate | char_t | Un caractère qui est testé pour être un substituant bas |

### ReturnValue

Vrai si les caractères spécifiés forment une paire de substituants, sinon - faux

## Voir aussi

* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Char::IsSurrogatePair(const String\&, int) method


Détermine si deux caractères consécutifs dans le tampon de caractères spécifié forment une paire de substituants.

```cpp
static bool System::Char::IsSurrogatePair(const String &str, int index)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| str | const String\& | Une chaîne |
| indice | int | Un indice basé sur zéro dans le tampon spécifié à partir duquel la séquence de caractères à tester commence |

### ReturnValue

Vrai si les caractères spécifiés forment une paire de substituants, sinon - faux

## Voir aussi

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
