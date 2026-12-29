---
title: "Metodo System::String::LastIndexOfAny"
linktitle: "LastIndexOfAny"
second_title: "Aspose.Font per C++"
description: "System::String::LastIndexOfAny method. Cerca qualsiasi dei caratteri passati nell'intera stringa in senso inverso. Confronta l'ultimo carattere della stringa con tutti i caratteri in anyOf, poi confronta quello precedente e così via. Restituisce l'indice della prima corrispondenza trovata in C++."
type: docs
weight: 2500
url: /it/cpp/system/string/lastindexofany/
---
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&) const method


Cerca uno qualsiasi dei caratteri passati nell'intera stringa all'indietro. Confronta l'ultimo carattere della stringa con tutti i caratteri in anyOf, poi confronta il precedente e così via. Restituisce l'indice della prima corrispondenza trovata.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


Cerca uno qualsiasi dei caratteri passati nella sottostringa all'indietro. Confronta l'ultimo carattere della stringa con tutti i caratteri in anyOf, poi confronta il precedente e così via. Restituisce l'indice della prima corrispondenza trovata.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |
| startindex | int32_t | [Index](../../index/) da cui iniziare la ricerca. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


Cerca uno qualsiasi dei caratteri passati nella sottostringa all'indietro. Confronta l'ultimo carattere della stringa con tutti i caratteri in anyOf, poi confronta il precedente e così via. Restituisce l'indice della prima corrispondenza trovata.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) di caratteri da cercare. L'ordine non è importante. |
| startindex | int32_t | [Index](../../index/) da cui iniziare la ricerca. |
| count | int32_t | Numero di caratteri da esaminare. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
