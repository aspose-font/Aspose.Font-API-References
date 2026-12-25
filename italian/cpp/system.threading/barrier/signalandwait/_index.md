---
title: "Metodo System::Threading::Barrier::SignalAndWait"
linktitle: "SignalAndWait"
second_title: "Aspose.Font per C++"
description: "Metodo System::Threading::Barrier::SignalAndWait. Segnala l'arrivo e blocca finché tutti i partecipanti non arrivano in C++."
type: docs
weight: 500
url: /it/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Segnala l'arrivo e blocca fino a quando tutti i partecipanti arrivano.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Vedi anche

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Segnala l'arrivo e blocca fino a quando tutti arrivano o il timeout scade.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) in ms, o -1 per attendere indefinitamente. |

### ReturnValue

True se la fase è completata, false in caso di timeout. In caso di timeout l'arrivo del chiamante viene annullato.

## Vedi anche

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
