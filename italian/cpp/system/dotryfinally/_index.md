---
title: "Metodo System::DoTryFinally"
linktitle: "DoTryFinally"
second_title: "Aspose.Font per C++"
description: "Metodo System::DoTryFinally. La funzione singola che emula il comportamento della dichiarazione try[-catch]-finally di C#''. Durante la traduzione della dichiarazione try[-catch]-finally di C#'' con l'opzione del traduttore finally_statement_as_lambda impostata su true, la dichiarazione viene tradotta nell'invocazione di questo metodo. Questo sovraccarico gestisce il caso in cui il valore di ritorno dell'oggetto funzione che implementa la parte try[-catch] della dichiarazione try[-catch]-finally è bool& in C++."
type: docs
weight: 18100
url: /it/cpp/system/dotryfinally/
---
## System::DoTryFinally(T\&&, F\&&) method


La funzione singola che emula il comportamento della dichiarazione try[-catch]-finally di C#'s. Durante la traduzione della dichiarazione try[-catch]-finally di C#'s con l'opzione del traduttore finally_statement_as_lambda impostata su true, la dichiarazione viene tradotta nell'invocazione di questo metodo. Questo sovraccarico gestisce il caso in cui il valore di ritorno dell'oggetto funzione che implementa la parte try[-catch] della dichiarazione try[-catch]-finally è bool&.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_nonovoid_boolref<T>::value, std::optional<Details::ResultOf<T, bool &>>> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo dell'oggetto funzione che implementa la parte try[-catch] della dichiarazione try[-catch]-finally emulata |
| F | Il tipo dell'oggetto funzione che implementa la parte finally della dichiarazione try[-catch]-finally emulata |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tryBlock | T\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte try[-catch] della dichiarazione try[-catch]-finally statemet emulata |
| finallyBlock | F\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte finally della dichiarazione try[-catch]-finally emulata |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


La funzione singola che emula il comportamento dell'istruzione try[-catch]-finally di C#. Durante la traduzione dell'istruzione try[-catch]-finally di C# con l'opzione del traduttore finally_statement_as_lambda impostata su true, l'istruzione viene tradotta nell'invocazione di questo metodo. Questo overload gestisce il caso in cui il valore di ritorno dell'oggetto funzione che implementa la parte try[-catch] dell'istruzione try[-catch]-finally è bool.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_boolref<T>::value, bool> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo dell'oggetto funzione che implementa la parte try[-catch] della dichiarazione try[-catch]-finally emulata |
| F | Il tipo dell'oggetto funzione che implementa la parte finally della dichiarazione try[-catch]-finally emulata |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tryBlock | T\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte try[-catch] della dichiarazione try[-catch]-finally statemet emulata |
| finallyBlock | F\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte finally della dichiarazione try[-catch]-finally emulata |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


La funzione singola che emula il comportamento dell'istruzione try[-catch]-finally di C#. Durante la traduzione dell'istruzione try[-catch]-finally di C# con l'opzione del traduttore finally_statement_as_lambda impostata su true, l'istruzione viene tradotta nell'invocazione di questo metodo.

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_void<T>::value> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo dell'oggetto funzione che implementa la parte try[-catch] della dichiarazione try[-catch]-finally emulata |
| F | Il tipo dell'oggetto funzione che implementa la parte finally della dichiarazione try[-catch]-finally emulata |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tryBlock | T\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte try[-catch] della dichiarazione try[-catch]-finally statemet emulata |
| finallyBlock | F\&& | L'oggetto funzione il cui corpo contiene l'implementazione della parte finally della dichiarazione try[-catch]-finally emulata |

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
