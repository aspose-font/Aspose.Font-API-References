---
title: "System::String::IndexOfAny metodo"
linktitle: "IndexOfAny"
second_title: "Aspose.Font per C++"
description: "System::String::IndexOfAny metodo. Ricerca in avanti dei caratteri in C++."
type: docs
weight: 1600
url: /it/cpp/system/string/indexofany/
---
## String::IndexOfAny(char_t, int) const method


Ricerca in avanti di carattere.

```cpp
int System::String::IndexOfAny(char_t c, int startIndex=0) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| c | char_t | Carattere da cercare. |
| startIndex | int | [Index](../../index/) da cui avviare la ricerca. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&) const method


Cerca uno qualsiasi dei caratteri passati nell'intera stringa. Confronta il primo carattere della stringa con tutti i caratteri in anyOf, poi confronta il secondo e così via. Restituisce l'indice del primo che corrisponde a uno dei caratteri target.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


Cerca uno qualsiasi dei caratteri passati nella sottostringa. Confronta il primo carattere della stringa con tutti i caratteri in anyOf, poi confronta il secondo e così via. Restituisce l'indice del primo che corrisponde a uno dei caratteri target.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |
| startindex | int32_t | [Index](../../index/) da cui iniziare la ricerca. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


Cerca uno qualsiasi dei caratteri passati nella sottostringa. Confronta il primo carattere della stringa con tutti i caratteri in anyOf, poi confronta il secondo e così via. Restituisce l'indice del primo che corrisponde a uno dei caratteri target.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |
| startindex | int32_t | [Index](../../index/) da cui iniziare la ricerca. |
| count | int32_t | Numero di caratteri da esaminare. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const String\&, int) const method


Di conseguenza cerca tutti i caratteri di str in questo. Se il primo carattere è trovato, viene restituita la sua posizione, altrimenti cerca il secondo e così via.

```cpp
int System::String::IndexOfAny(const String &str, int startIndex=0) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| str | const String\& | [String](../) di caratteri da cercare. L'ordine dei caratteri è importante. |
| startIndex | int | Posizione da cui iniziare la ricerca. |

### ReturnValue

[Index](../../index/) of first found character or -1 if none is found.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
