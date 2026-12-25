---
title: "Metodo System::String::LastIndexOf"
linktitle: "LastIndexOf"
second_title: "Aspose.Font per C++"
description: "Metodo System::String::LastIndexOf. Ricerca all'indietro di un carattere in C++."
type: docs
weight: 2400
url: /it/cpp/system/string/lastindexof/
---
## String::LastIndexOf(char_t) const method


Ricerca all'indietro di carattere.

```cpp
int System::String::LastIndexOf(char_t value) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | char_t | Carattere da cercare. |

### ReturnValue

[Index](../../index/) of last character position or -1 if not found.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t) const method


Ricerca all'indietro di carattere.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | char_t | Carattere da cercare. |
| startIndex | int32_t | [Index](../../index/) da cui avviare la ricerca. |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(char_t, int32_t, int32_t) const method


Ricerca all'indietro di carattere.

```cpp
int System::String::LastIndexOf(char_t value, int32_t startIndex, int32_t count) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | char_t | Carattere da cercare. |
| startIndex | int32_t | [Index](../../index/) da cui avviare la ricerca. |
| count | int32_t | Numero di caratteri da esaminare |

### ReturnValue

[Index](../../index/) of last character position since startIndex or -1 if not found.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, System::StringComparison) const method


Ricerca all'indietro di sottostringa.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex, System::StringComparison comparison_type) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| str | const String\\& | Sottostringa da cercare. |
| startIndex | int | Posizione nella stringa di origine da cui avviare la ricerca. |
| comparison_type | System::StringComparison | Modalità [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Vedi anche

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int) const method


Ricerca all'indietro di sottostringa.

```cpp
int System::String::LastIndexOf(const String &str, int startIndex=INT32_MAX) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| str | const String\\& | Sottostringa da cercare. |
| startIndex | int | Posizione nella stringa di origine da cui avviare la ricerca. |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Vedi anche

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, System::StringComparison) const method


Ricerca all'indietro di sottostringa.

```cpp
int System::String::LastIndexOf(const String &str, System::StringComparison comparison_type) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| str | const String\\& | Sottostringa da cercare. |
| comparison_type | System::StringComparison | Modalità [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns string length.

## Vedi anche

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOf(const String\&, int, int, StringComparison) const method


Ricerca all'indietro di sottostringa.

```cpp
int System::String::LastIndexOf(const String &value, int startIndex, int count, StringComparison comparisonType) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | const String\\& | Sottostringa da cercare. |
| startIndex | int | Posizione nella stringa di origine da cui avviare la ricerca. |
| count | int | Numero di caratteri da esaminare. |
| comparisonType | StringComparison | Modalità [Comparison](../../comparison/). |

### ReturnValue

[Index](../../index/) of last found substring or -1 if not found. For empty lookup string, always returns startIndex+count.

## Vedi anche

* Enum [StringComparison](../../stringcomparison/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
