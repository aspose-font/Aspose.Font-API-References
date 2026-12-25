---
title: "Metodo System::Get"
linktitle: "Get"
second_title: "Aspose.Font per C++"
description: "Metodo System::Get. Funzione per ottenere l'elemento N-esimo di una tupla fornita. Sovraccarico per oggetto base in C++."
type: docs
weight: 22300
url: /it/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


Funzione per ottenere l'elemento N-esimo di una tupla fornita. Sovraccarico per oggetto base.

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| Parametro | Descrizione |
| --- | --- |
| N | indice dell'elemento. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| oggetto | const SharedPtr\<Object\>\& | oggetto da ispezionare. |

### ReturnValue

valore dell'elemento N-esimo della tupla convertito in oggetto.

## Vedi anche

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


Funzione per ottenere l'elemento N-esimo di una tupla fornita. Sovraccarico per puntatori condivisi.

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| Parametro | Descrizione |
| --- | --- |
| N | indice dell'elemento. |
| T | tipo dell'oggetto ispezionato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| oggetto | const SharedPtr\<T\>\& | oggetto da ispezionare. |

### ReturnValue

valore dell'elemento N-esimo della tupla.

## Vedi anche

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


Funzione per ottenere l'elemento N-esimo di una tupla fornita. Sovraccarico per oggetti con metodo Deconstruct.

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| Parametro | Descrizione |
| --- | --- |
| N | indice dell'elemento. |
| T | tipo dell'oggetto ispezionato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| oggetto | const T\& | oggetto da ispezionare. |

### ReturnValue

valore dell'elemento N-esimo della tupla.

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


Ottiene l'elemento N-esimo della tupla di valore.

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| Parametro | Descrizione |
| --- | --- |
| N | indice dell'elemento. |
| Argomenti | elementi della tupla. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tupla | const ValueTuple\<Args...\>\& | tupla da cui ottenere l'elemento. |

### ReturnValue

valore dell'elemento N-esimo della tupla.

## Vedi anche

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


Implementazione per le espressioni collection[index].

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo di collezione. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| collezione | T\& | Oggetto collezione. |
| index | const Index\& | Indice dell'elemento di tipo [System.Index](../index/). |

### ReturnValue

Elemento della collezione all'offset calcolato.

## Vedi anche

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


Restituisce una porzione della collezione specificata definita dall'intervallo fornito.

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| collezione | T\& | La collezione da porzionare. |
| intervallo | const Range\& | L'intervallo che specifica i limiti della porzione. |

### ReturnValue

Una vista o porzione della collezione dall'offset iniziale calcolato e dalla lunghezza.

## Vedi anche

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
